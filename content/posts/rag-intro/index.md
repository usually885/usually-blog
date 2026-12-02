+++
date = '2026-12-02T21:43:34+08:00'
draft = false
title = 'RAG入门'
+++

RAG检索实现的一般流程

![image-20261130193835575](image-20261130193835575.png)





# 数据来源为markdown

本地RAG检索大致流程

![mermaid-diagram](mermaid-diagram.png)

文档目录注册成知识库

读取文件

切块（还要给切块增加一点背景知识）

向量化

Embedding 把一个片段转换成一个 256 维向量

FAISS 在检索时载入向量，建立内存索引。

## 读取文件

写个loader.py 程序文件

这个文件只需要实现读取知识库文件，并且 包装成 Document 对象：存 file_name、source（绝对路径）、text（全文）

```python
from dataclasses import dataclass
from pathlib import Path
# 当前 loader.py 所在的目录。
NOTES_DIR = Path(__file__).resolve().parent
SUPPORTED_EXTENSIONS = {".md", ".markdown", ".txt"}

@dataclass
class Document:
    """一篇完整的原始文档，目前还没有切块。"""

    file_name: str
    source: str
    text: str

def load_documents(folder: Path) -> list[Document]:
    documents = []
    for path in sorted(folder.iterdir()):
        # 忽略子目录、Python 文件等内容。
        if not path.is_file():
            continue
        if path.suffix.lower() not in SUPPORTED_EXTENSIONS:
            continue
        text = path.read_text(encoding="utf-8-sig")
        if not text.strip():
            print(f"跳过空文件：{path.name}")
            continue
        document = Document(
            file_name=path.name,
            source=str(path.resolve()),
            text=text,
        )
        documents.append(document)
    return documents

def main():
    documents = load_documents(NOTES_DIR)
    print(f"共读取到 {len(documents)} 篇笔记")
    for document in documents:
        print("-" * 50)
        print(f"文件名：{document.file_name}")
        print(f"来源：{document.source}")
        print(f"字符数：{len(document.text)}")
        print("正文前 150 个字符：")
        print(document.text[:150])

if __name__ == "__main__":
    main()
```

## 文本切片

### 固定长度滑动窗口切片

chunk_size :每个片段最多的字符

overlap：前后两个片段重叠的字符

写个chunker.py

```python
from dataclasses import dataclass

from agent_han.rag_lab.loader import (
    Document,
    NOTES_DIR,
    load_documents,
)
@dataclass
class Chunk:
    """从一篇文档中切出来的片段。"""
    file_name: str
    source: str
    chunk_index: int
    start_char: int
    end_char: int
    text: str
def split_document(
    document: Document,
    chunk_size: int = 400,
    overlap: int = 80,
) -> list[Chunk]:
    if chunk_size <= 0:
        raise ValueError("chunk_size 必须大于 0")
    if not 0 <= overlap < chunk_size:
        raise ValueError("必须满足 0 <= overlap < chunk_size")
    text = document.text
    chunks = []
    start = 0
    while start < len(text):
        end = min(start + chunk_size, len(text))
        chunk_text = text[start:end]
        # 跳过只有空白的片段，但保留有效片段的原始内容。
        if chunk_text.strip():
            chunk = Chunk(
                file_name=document.file_name,
                source=document.source,
                chunk_index=len(chunks),
                start_char=start,
                end_char=end,
                text=chunk_text,
            )
            chunks.append(chunk)
        # 已经处理到正文末尾，停止切分。
        if end == len(text):
            break
        # 下一块从当前块末尾往前回退 overlap 个字符。
        start = end - overlap
    return chunks
def main():
    documents = load_documents(NOTES_DIR)
    total_chunks = 0
    for document in documents:
        chunks = split_document(
            document,
            chunk_size=400,
            overlap=80,
        )
        total_chunks += len(chunks)
        print("=" * 60)
        print(f"文件：{document.file_name}")
        print(f"原文字符数：{len(document.text)}")
        print(f"生成片段数：{len(chunks)}")
        # 先查看每篇文章的前 3 个片段。
        for chunk in chunks[:3]:
            print("-" * 40)
            print(f"片段序号：{chunk.chunk_index}")
            print(f"字符范围：[{chunk.start_char}, {chunk.end_char})")
            print(f"片段字符数：{len(chunk.text)}")
            print("内容预览：")
            print(repr(chunk.text[:120]))
    print(f"\n共处理 {len(documents)} 篇文档，生成 {total_chunks} 个片段")

if __name__ == "__main__":
    main()
```

总的来说就是简单的对上一步读取的文件进行切块分区 没啥难的

### 按照markdown标题切片

**核心思路：把 Markdown 标题作为章节边界，并保留标题层级，让每个片段具有明确的主题。**

Markdown 使用 `#` 的数量表示标题级别：

```text
# 一级标题
## 二级标题
### 三级标题
```

例如一段内容包含下面的结构：

```text
## 文本切分
### 标题切片
介绍标题边界、层级关系……

### 段落切块
介绍空行边界、段落合并……
```

以每个标题为边界，可以分别得到“标题切片”和“段落切块”的正文，并保存章节路径：

```text
片段一：文本切分 / 标题切片
片段二：文本切分 / 段落切块
```

**核心算法：逐行扫描 + 标题路径栈 + 代码围栏状态。**

1. 从上到下读取文本，记录当前字符位置。
2. 在代码围栏外识别标题，得到标题级别和标题名称。
3. 遇到新标题时，保存前一个片段。
4. 更新标题路径，把新标题的位置作为下一片段的起点。
5. 扫描结束后，保存剩余正文。

标题路径可以用列表模拟栈。遇到新标题时，移除同级及更低级的旧标题，保留它的祖先标题，再加入新标题：

```python
def update_heading_path(headings, level, label):
    headings = [
        (depth, name)
        for depth, name in headings
        if depth < level
    ]
    headings.append((level, label))
    return headings
```

例如：

```text
遇到二级标题“文本切分”：
[(2, "文本切分")]

遇到三级标题“标题切片”：
[(2, "文本切分"), (3, "标题切片")]

遇到三级标题“段落切块”：
[(2, "文本切分"), (3, "段落切块")]
```

同级标题表示主题发生切换，因此旧的三级标题被新标题替换，二级标题继续保留。

**识别标题时，要排除代码围栏内部的内容。**

围栏由连续的反引号或波浪线标记。扫描时需要记录是否位于围栏内部，直到遇到匹配的结束标记才恢复标题识别。这样可以避免把代码中的 `# 注释` 当成章节标题。

**切分粒度取决于采用哪些标题级别。**

- 所有级别都作为边界：片段更细，但可能产生很短的标题块。
- 只在较高层级切分：保留较完整的章节，但单块可能很长。
- 先按标题切分，再对长章节按段落或递归切分：同时利用章节主题和长度预算。

标题切分本身不保证片段长度。如果标题后紧跟子标题，父标题可能几乎没有正文；可以保留其层级信息，再把过短的标题块附着到后续内容。

向量化时，可以将文档标题、章节路径和片段正文组合为输入，帮助片段保留背景。需要引用原文时，应另外保存来源和字符起止位置，避免添加背景文字后破坏原文定位。

这种方式适合标题结构清晰的技术文档、学习笔记和操作手册。标题缺失、层级混乱或同一章节内容过长时，还需要结合其他切分规则。


### 按照段落切块

**核心思路：先按空行识别段落，再按原文顺序合并相邻的短段落。**

一个段落通常包含一段相对完整的解释。以段落为基本单位，可以减少从一句话中间断开的情况；把短段落合并，又可以避免片段过碎。

**核心算法分成两步：识别段落 + 贪心合并。**

第一步，利用空行识别候选段落。空行中可能包含空格或制表符，也要考虑不同的换行形式。

第二步，维护一个“当前块”。每加入一个段落前，计算合并后的长度：

- 没有超过目标长度：继续加入当前块。
- 超过目标长度且当前块非空：先保存当前块，再用这个段落开启新块。
- 所有段落处理结束后：保存最后一个块。

下面的示例直接接收文本并返回字符串列表：

```python
import re

def split_by_paragraph(text, chunk_size=400):
    if chunk_size <= 0:
        raise ValueError("chunk_size 必须大于 0")

    paragraphs = [
        paragraph
        for paragraph in re.split(
            r"\r?\n[ \t]*\r?\n(?:[ \t]*\r?\n)*",
            text,
        )
        if paragraph.strip()
    ]

    chunks = []
    current = ""
    for paragraph in paragraphs:
        candidate = current + "\n\n" + paragraph if current else paragraph
        if current and len(candidate) > chunk_size:
            chunks.append(current)
            current = paragraph
        else:
            current = candidate

    if current:
        chunks.append(current)
    return chunks
```

“贪心”就是按原文顺序尽量把当前块装满，确定一个块后继续向后处理，不回头枚举所有可能的组合。

例如四个段落的正文长度分别为 120、180、150、100 字符，段落间用两个换行连接，目标长度为 400：

```text
P1 + P2：120 + 2 + 180 = 302，可以合并
再加 P3：302 + 2 + 150 = 454，超过 400
    → 保存块 1：[P1, P2]

P3 + P4：150 + 2 + 100 = 252
    → 保存块 2：[P3, P4]
```

**完整段落优先时，`chunk_size` 是目标长度。**

如果一个段落本身有 800 字符，上面的算法会完整保留这个段落，因此仍可能出现超过 400 字符的块。如果必须限制最大长度，可以对超长段落继续按句子或递归方式拆分。

这种只依赖空行的算法不会自动识别标题、代码围栏和表格。代码内部的空行也可能触发切分，不同章节的短段落可能被合并；需要保护这些结构时，应先识别结构边界。

上面的示例没有设置重叠。需要重叠时，可以保留上一块尾部的完整段落，但要同时控制下一块的长度和起点推进。

示例中用两个换行重新连接段落，会统一段落间距。需要精确引用原文时，可以记录段落的字符起止位置，再按原文范围生成最终片段。

这种方式适合段落清晰的说明性文本。它依赖文本本身的排版，不能仅凭空行判断是否发生了话题变化。


### 递归切块

**核心思路：先尝试较大的自然边界，只有仍然过长的部分才继续使用更细的边界，最后按字符兜底。**

处理过程分成两个阶段：

```text
原文
    ↓ 递归细分
长度不超过预算的小单元
    ↓ 按原文顺序合并
最终片段，可保留尾部单元作为重叠
```

分隔符可以按下面的优先级排列：

```python
SEPARATORS = (
    "\n\n",  # 段落
    "\n",    # 换行
    "。",
    "！",
    "？",
    "；",
    ". ",
    "; ",
    " ",     # 空格
    "",      # 最后按字符切分
)
```

**递归停止条件：当前单元的长度已经不超过 `chunk_size`。**

算法的伪代码：

```text
递归拆分(当前文本, 分隔符级别):
    如果当前文本不超过长度上限:
        返回当前文本

    取当前级别的分隔符

    如果已经到字符兜底级别:
        按长度上限切分并返回

    用当前分隔符拆出若干部分
    对每一部分调用 递归拆分(该部分, 下一级别)
    汇总结果
```

“递归”体现在同一个拆分过程不断作用于更小的文本：先处理大范围，只有超长部分继续向更细的分隔符推进。

例如一段 900 字符的文本没有空行，按换行处理后仍然太长，就继续尝试句号。假设最终得到 150、180、220、350 字符的四个单元，按 400 字符预算合并时可得到：

```text
块 1：[150, 180]，共 330 字符
块 2：[220]
块 3：[350]
```

这里假设分隔符已经包含在单元长度中。拆分时应保留句号、换行等内容，使单元重新连接后仍能还原原文。

如果文本没有可用分隔符，例如很长的连续字符串，最后按字符切开。只要每个小单元都不超过上限，合并阶段也检查长度，就能保证最终片段不超过 `chunk_size`。

**合并阶段同样可以采用贪心策略。**

按顺序加入小单元，能放下就继续加入，放不下就保存当前块，再构造下一块。

**重叠可以按完整单元保留。**

输出当前块后，从它的头部逐个移除旧单元，保留符合预算的尾部：

- 保留尾部的长度不超过 `overlap`。
- 保留尾部后，下一块仍然能加入新的单元。
- 下一块的起点必须向后推进，避免不断输出同一内容。

例如 `overlap=60`：

```text
上一块：[140 字符][180 字符][40 字符]
下一块：                    [40 字符][后续内容……]
```

按完整单元重叠时，实际重叠可能只有 40 字符，也可能为 0。如果要求严格重叠指定字符数，就需要从上一块尾部截取固定长度，这可能截断一个完整单元。两种规则应根据需求选择。

参数通常需要满足：

```text
chunk_size > 0
0 <= overlap < chunk_size
```

这里使用字符数衡量长度。模型输入限制通常按 token 计算，需要根据实际输入预算选择相应的长度函数。

递归切块能够兼顾自然边界和长度上限，但分隔符本身不能保证语义完整，也不会自动识别代码和表格。可以先按标题或结构确定范围，再在范围内部递归细分。


### 语义切块

**核心思路：把相邻文本单元变成向量，用距离变化寻找切分边界，同时控制最终片段长度。**

先把文本拆成句子或短单元，计算它们的向量表示，再比较相邻单元的语义差异。差异较大的位置可以作为话题变化的候选边界。

处理流程：

```text
文本
    ↓ 按句号、问号、空行等拆分
候选单元
    ↓ 超长单元继续细分
短单元
    ↓ 同一个 Embedding 模型
各单元的向量
    ↓ 归一化，计算相邻向量的距离
候选语义边界
    ↓ 结合长度预算合并
最终片段
```

也可以先按标题划分章节，再在每个章节内部进行语义切块，以避免跨章节合并。

**第一步：准备候选单元。**

可以先按句子或段落拆分。单元过长会降低边界的精细程度，过短则可能缺少上下文，因此需要结合文本特点选择粒度。

例如设置 `unit_size=160`，表示对超过 160 字符的候选单元继续细分。需要保留背景时，可以在模型输入中添加统一的文档标题和章节路径。

**第二步：计算相邻单元的余弦距离。**

假设有 N 个单元，每条向量有 D 维，向量矩阵的形状就是 `(N, D)`。先把每条向量归一化，再计算相邻向量的点积：

```python
import numpy as np

# vectors 是已经生成的二维向量矩阵，形状为 (N, D)。
vectors = np.asarray(vectors, dtype=np.float32)
if vectors.ndim != 2 or not np.isfinite(vectors).all():
    raise ValueError("向量形状或数值无效")

norms = np.linalg.norm(vectors, axis=1, keepdims=True)
if np.any(norms == 0):
    raise ValueError("零向量无法计算余弦相似度")
vectors = vectors / norms

similarities = np.sum(vectors[:-1] * vectors[1:], axis=1)
distances = np.clip(1.0 - similarities, 0.0, 2.0)
```

其中：

```text
vectors[:-1]：第 0 行到倒数第 2 行
vectors[1:] ：第 1 行到最后一行

对应比较：第 0 行与第 1 行、第 1 行与第 2 行……
```

N 个单元会得到 N-1 个相邻距离。归一化后的点积等于余弦相似度：

```text
余弦相似度 = 相邻单位向量的点积
余弦距离   = 1 - 余弦相似度
```

距离越大，表示相邻单元在向量空间中越不相似。下面是假设分数：

```text
相邻单元：S1-S2  S2-S3  S3-S4  S4-S5
相似度：   0.92   0.88   0.25   0.90
距离：     0.08   0.12   0.75   0.10

候选切分：[S1, S2, S3] | [S4, S5]
```

**第三步：设置切分阈值。**

一种方法是使用固定距离阈值，另一种方法是用当前文本距离分布的百分位数作为相对阈值。例如：

```python
# distances 非空时，取距离的第 90 百分位数。
threshold = float(np.percentile(distances, 90))
break_after = set(
    np.flatnonzero(distances > threshold).tolist()
)
```

这里的 `90` 表示距离分布的第 90 百分位数。只有距离严格大于阈值的位置才成为语义切分点。

对于同一组距离，提高百分位会减少或保持切分点数量，降低百分位会增加或保持切分点数量。百分位是边界选择参数，不表示语义可信度。

使用相对阈值时，需要注意：

- 距离相同或候选单元很少时，可能没有距离严格超过阈值。
- 只有一个单元时没有相邻距离，应直接保留该单元。
- 候选单元为空时返回空结果，避免对空距离数组计算百分位。
- 相对较大的距离仍需结合实际文本判断，不能保证一定对应话题变化。

**第四步：结合长度预算生成最终块。**

```text
按顺序加入候选单元：
    如果前一个间隙是语义切分点
    或加入当前单元后会超过 chunk_size：
        保存上一块
        从当前单元开始新块
```

例如 `break_after` 中的下标 2 表示在第三个单元后切开，即 `units[2]` 与 `units[3]` 之间。

假设 `chunk_size=400`，即使没有明显的语义变化，长度达到上限时也需要断开。要严格限制最终长度，候选单元本身也必须不超过这个上限。

这种方式需要额外计算候选单元的向量，边界质量受模型、单元粒度和阈值影响。按标点拆句时，还应考虑代码、表格等结构的保护，避免从结构内部产生不合适的边界。

**候选单元的向量用于选择切分边界；建立知识库索引时，还需要对最终合并完成的片段生成向量。** 单元和片段的正文长度之外，还应为添加到模型输入中的标题、上下文等内容预留 token 预算。


## embedding向量

将切好的片段转化成Embedding向量

embedding模型：多语言文本向量模型，输出一个256维向量，也输出一个同维度向量。程序比较这两个向量，找出最相近的笔记片段。

作用类似于：

```
“SQL 注入有哪些检测方法？”
        ↓ Embedding 模型
    一串 256 维数字

每条笔记片段
        ↓ 同一个 Embedding 模型
    一串 256 维数字

比较问题向量和片段向量
        ↓
找出相似度最高的片段
```

````
from pathlib import Path
import numpy as np
from fastembed import TextEmbeddin
from agent_han.rag_lab.chunker import split_document
from agent_han.rag_lab.loader import NOTES_DIR, load_documents

MODEL_NAME = "minishlab/potion-multilingual-128M"
# 复用这个项目的本地模型缓存，避免重复下载。
PROJECT_ROOT = Path(__file__).resolve().parents[3]
MODEL_CACHE = PROJECT_ROOT / ".rag" / "models"
def normalize_vectors(vectors) -> np.ndarray:
    """把向量转换成 float32 单位向量，便于计算余弦相似度。"""
    vectors = np.asarray(vectors, dtype=np.float32)
    if vectors.ndim == 1:
        vectors = vectors.reshape(1, -1)
    if vectors.size == 0:
        raise ValueError("没有向量，请检查是否读取到了笔记和切片")
    if not np.isfinite(vectors).all():
        raise ValueError("向量中包含无效数值")
    norms = np.linalg.norm(vectors, axis=1, keepdims=True)
    if np.any(norms == 0):
        raise ValueError("发现零向量，无法计算相似度")
    return vectors / norms

def main():
    # 1. 加载笔记。
    documents = load_documents(NOTES_DIR)
    # 2. 把每篇笔记切成片段。
    chunks = []
    for document in documents:
        chunks.extend(split_document(document))
    if not chunks:
        raise ValueError("没有生成片段，请先检查文档加载和切片步骤")
    print(f"文档数：{len(documents)}")
    print(f"片段数：{len(chunks)}")
    # 3. 加载本地 Embedding 模型。
    model = TextEmbedding(
        model_name=MODEL_NAME,
        cache_dir=str(MODEL_CACHE),
    )
    # 4. 每个片段生成一个向量。
    texts = [chunk.text for chunk in chunks]
    passage_vectors = list(
        model.passage_embed(texts, batch_size=16)
    )
    vectors = normalize_vectors(passage_vectors)

    print(f"向量矩阵形状：{vectors.shape}")
    print(f"每条向量的维度：{vectors.shape[1]}")
    # 5. 用同一个模型把问题也转换成向量。
    question = "SQL 注入有哪些常见检测方法？"
    query_vector = normalize_vectors(
        list(model.query_embed(question))
    )
    # 6. 计算问题与所有笔记片段的相似度。
    scores = vectors @ query_vector[0]
    # 7. 先查看得分最高的 5 个片段。
    top_positions = np.argsort(scores)[::-1][:5]

    print(f"\n问题：{question}")
    for rank, position in enumerate(top_positions, start=1):
        chunk = chunks[int(position)]

        print("\n" + "=" * 60)
        print(f"排名：{rank}")
        print(f"相似度：{scores[position]:.4f}")
        print(f"文件：{chunk.file_name}")
        print(f"字符范围：[{chunk.start_char}, {chunk.end_char})")
        print(chunk.text[:500])

if __name__ == "__main__":
    main()
````

语义相近的文本，向量方向也相近

### 向量归一化（实现函数 np.linalg.norm(vectors, axis=1, keepdims=True)） vectors/norm

这里的两个参数：

- `axis=1`：按行计算，也就是每一行单独计算向量长度。
- `keepdims=True`：保留维度，方便后面进行矩阵广播运算。

在我的理解上就是实现求该方向上的单位向量。**消除向量长度（模长）的影响，让我们能够通过向量夹角判断文本之间的语义相似程度。**![image-20261201211431068](image-20261201211431068.png)

**为什么要求单位向量**：

1. 使相似度度量等价于余弦相似度

归一化后，向量点积 = 余弦相似度：

cos⁡(a,b)=a⋅b∥a∥∥b∥cos(**a**,**b**)=∥**a**∥∥**b**∥**a**⋅**b**

当 ∥a∥=∥b∥=1∥**a**∥=∥**b**∥=1 时，a⋅b**a**⋅**b** 直接等于余弦相似度。这样：

- **用内积检索即等价于余弦检索**，无需在每次计算时额外做除法
- FAISS、ScaNN、Milvus 等向量索引库的内积（IP）索引可以直接当作余弦索引使用

2. 消除向量模长带来的偏差

未归一化的 embedding 中，向量模长可能承载"重要性"或"置信度"信息，但在语义检索场景中，我们通常只关心**方向**（语义方向），不关心长度。模长差异会导致：

- 长向量在点积中占优，短向量被压制
- 相似度分数范围不可控，阈值难以设定

归一化后所有向量落在单位超球面上，相似度分数稳定在 [−1,1][−1,1]，便于设定统一阈值。

### embedding模型 生成向量

本地实例化Embedding模型对象，负责生成向量

```
model = TextEmbedding(
    model_name=MODEL_NAME,
    cache_dir=str(MODEL_CACHE),
)
```

调用模型实现向量化

```
texts = [chunk.text for chunk in chunks]   # 提取chunk文本

passage_vectors = list(
    model.passage_embed(texts, batch_size=16)   # 知识库文本转换为向量，批量处理16条文本
)

vectors = normalize_vectors(passage_vectors)
```

passafe_embed() 将知识库转化为向量

querry_embed() 处理用户问题 向量化

```
question = "SQL 注入有哪些常见检测方法？"

query_vector = normalize_vectors(
    list(model.query_embed(question))
)
```

也需要对用户提出的问题生成的向量进行归一化

### 向量检索（计算余弦相似度）

@ 是python中的矩阵乘法运算符

```
scores = vectors @ query_vector[0]
```

归一化之后的vector 和query_vector[0]的矩阵乘积就等于余弦值

![image-20261201215326376](image-20261201215326376.png)

![image-20261201215745012](image-20261201215745012.png)

向量夹角越小，余弦相似度越高

### Top-K检索

```
top_positions = np.argsort(scores)[::-1][:5]
```

取前五个检索	

