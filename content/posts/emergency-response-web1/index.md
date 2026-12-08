+++
date = '2026-12-09T00:59:07+08:00'
draft = false
title = '应急响应-知攻善防web1'
+++

## 过关条件

shell密码：是指的是攻击者上传的Webshell（后门）的连接密码

攻击者的ip地址

攻击者的隐藏账户名称

攻击者挖矿程序的矿池域名(仅域名)    

```
挖矿程序：
攻击者通过漏洞把挖矿程序丢到服务器上运行，导致在后台疯狂运算，占用cpu
矿池：
挖矿程序需要连接到一个矿池，来接收任务，矿池地址就是一个域名
```

有实力的可以尝试着修复漏洞

## 过关详解

**shell密码**

打开小皮看看网站，发现是个EMLOG![image-20261208214602945](image-20261208214602945.png)

第一步就是：去排查shell文件，在日志文件里面去搜索shell关键词 直接找到shell文件

![image-20261208214925990](image-20261208214925990.png)

打开之后直接就能看到默认密码  rebeyond

![屏幕截图 2026-12-08 215045](screenshot-20261208215045.png)

**攻击者ip地址**

通过刚才的日志文件，很明显看到shell上传的ip为192.168.126.1

**攻击者的隐藏账户名称**

可以通过windows自带的控制面板找到用户和账号，上面的可疑账户就是攻击者创建的

![image-20261208215430729](image-20261208215430729.png)

**攻击者挖矿程序的矿池域名(仅域名)**

看攻击者创建的用户下有个 Kuang 文件，不小心双击给运行了，虚拟机直接炸掉，内存占用百分百 很卡 

![image-20261208215933384](image-20261208215933384.png)



pyinstaller： Python 程序的“自解压压缩包”。攻击者写好挖矿脚本后，用 PyInstaller 把它打包成 `kuang.exe`，这样丢到你的靶机服务器上，即使服务器没装 Python，双击也能直接跑起来挖矿。它会把 Python 脚本编译成字节码（`.pyc` 文件）藏在这个 exe 里面。

pyinstaller打包进去的是编译后的.pyc字节码文件，使用pyinstxtractor反编译得出源码

就需要先去给虚拟机配置网卡，连上网去拉取github上的pyinstxtractor来完成反编译

![image-20261208222729311](image-20261208222729311.png)

配置好该死的环境 然后去完成反编译

经过一大堆繁琐的环境问题，终于也是成功反编译，拿到最终结果

![image-20261208223842334](image-20261208223842334.png)

## 漏洞复现

去搜索emlog cms就可以看到一大堆漏洞，但是是需要去抓包进行版本识别，但是这里靶场，直接跟着复现就完事了，靶机没有安装bp等

登录发现 直接是个弱口令 admin 123456

这个系统我们需要利用到的就是插件安装去完成webshell植入后台

是一个plugin.php的漏洞

```php
if ($action == 'upload_zip') {
    LoginAuth::checkToken();

    // 获取上传文件
    $zipfile = $_FILES['pluzip'];

    // 检查 ZIP 后缀
    if (getFileSuffix($zipfile['name']) != 'zip') {
        emDirect("./plugin.php?error_f=1");
    }

    // 解压插件
    $ret = emUnZip(
        $zipfile['tmp_name'],
        '../content/plugins/',
        'plugin'
    );
}
```

漏洞原因：
文件解压过程缺少充分的安全校验，导致经过认证的后台用户能够上传包含恶意 PHP 文件的插件包。

![image-20261209004447557](image-20261209004447557.png)

写好之后上传文件，

![image-20261209005148388](image-20261209005148388.png)

这里还有关键点就是，核心的源码分析

### **分析核心源码：emUnZip()**

漏洞分析的核心在：

```
include/lib/common.php
```

其中的 `emUnZip()` 函数。

关键代码如下：

```
$r = explode('/', $zip->getNameIndex(0), 2);

$dir = isset($r[0]) ? $r[0] . '/' : '';

switch ($type) {
    case 'plugin':
        $plugin_name = substr($dir, 0, -1);

        $re = $zip->getFromName(
            $dir . $plugin_name . '.php'
        );

        if (false === $re)
            return -1;

        break;
}
```

我们逐行拆解。

### **1. 获取 ZIP 中第一个文件的路径**

```
$r = explode('/', $zip->getNameIndex(0), 2);
```

这里有两个关键函数：

- `$zip->getNameIndex(0)`：获取 ZIP 压缩包中第一个文件条目的名称。
- `explode('/', ..., 2)`：按照 `/` 分割路径，最多分割成两部分。

假设 ZIP 中第一个条目的路径是：

```
shell/shell.php
```

那么：

```
$r = [
    0 => 'shell',
    1 => 'shell.php'
];
```

因此，第一个元素 `$r[0]` 就是插件目录名称。

### **2. 获取插件目录**

```
$dir = isset($r[0]) ? $r[0] . '/' : '';
```

这里给目录名称拼接一个 `/`。

得到：

```
$dir = 'shell/';
```

### **3. 获取插件名称**

```
$plugin_name = substr($dir, 0, -1);
```

`substr()` 是 PHP 的字符串截取函数。

这里的 `0, -1` 表示从字符串开头截取，一直截取到最后一个字符之前。

所以：

```
$dir = 'shell/';
$plugin_name = 'shell';
```

### **4. 最关键的代码：检查主文件是否存在**

```
$re = $zip->getFromName(
    $dir . $plugin_name . '.php'
);

if (false === $re) {
    return -1;
}
```

现在把变量代入：

```
$re = $zip->getFromName('shell/shell.php');
```

`getFromName()` 的作用是从 ZIP 压缩包中读取指定名称的文件内容。

如果找到文件，就返回文件内容；如果找不到，就返回 `false`。

所以，程序实际上要求：

```
ZIP 内部必须存在：

shell/shell.php
```

这就是为什么插件目录和 PHP 主文件必须同名。

