+++
date = '2026-12-10T22:39:47+08:00'
draft = false
title = '应急响应-知攻善防linux1'
+++

> https://blog.csdn.net/m0_73360524/article/details/149000005
> 很不错的解题文章，思路很棒



打开靶机一看就是个centos7的linux主机，密码是个弱密码defend

并且桌面上有解体的文件

./解题Script.sh

![image-20261210211820345](image-20261210211820345.png)

但是不知道为啥我的运行不了，只能上网去搜搜这个

过关条件：
**黑客的ip地址，**

**遗留下的三个flag**

## 查看各种日志

lastb 这个命令用来 记录所有的登录失败尝试，但是这里我们登陆的是地权限用户，去看看sudo，以及高权限用户有没有

![image-20261210213101800](image-20261210213101800.png)

成功发现在sudo权限组

![image-20261210213511994](image-20261210213511994.png)

查看日志很明显能看到ip为 192.168.75.129的一直在错误登录，这个应该就是黑客ip，过关条件之一

下一个条件查找三个flag，自然想到的就是find去全局搜索查找，

```
find / -name "*flag" 2>/dev/null             //全局查找文件名
grep -rn "flag" / 2>/dev/null                 //全局搜索文件内包含flag的字样
grep -rnE 'flag\{[^}]*\}' / 2>/dev/null      //正则匹配字样
find . -type f -exec grep -H --color=always "flag{.*}" {} + 2>/dev/null
```

按照道理上来说是能去查找出flag文件的，但是不知道为什么。除了第一二个，其他的都是查找不出来，一直加载

**排查用户历史命令**

![image-20261210221007297](image-20261210221007297.png)

能看到除了几个1我试用过的，这个flag就是历史写进去的

所以找到第一个flag，

### rc.local 

**/etc/rc.d/rc.local** :`/etc/rc.d/rc.local` 是 Linux 系统中的一个**开机启动脚本文件**，主要用于配置系统启动时自动执行的自定义命令。

![image-20261210221432106](image-20261210221432106.png)

去看了下这个rc.local的开机启动脚本文件，发现第二个flag

到这里我就没啥思路去找第三个flag了，查看了下官方wp，原来在应急响应视角里面，对修改时间也特别敏感

![image-20261210222202083](image-20261210222202083.png)

这里看到rc.local 文件的修改日期和这个passwd文件的修改日期，就感觉出看起来没有什么异常的账户，但是其实是有后门用户被创建了应该

### **/var/log/secure**文件

`/var/log/secure` 是 Linux 系统中非常重要的**安全认证日志文件**，主要记录用户身份认证、SSH 登录、sudo 权限操作等安全相关事件。

常见记录包括：

- SSH 登录成功。
- SSH 登录失败。
- 用户执行 sudo 命令。
- 用户身份认证失败。
- su 切换用户。
- SSH 暴力破解尝试。

**排查近期新增or删减用户**

```
sudo grep -E 'Mar 18.*(useradd|userdel|new user|delete user)' /var/log/secure
```

![image-20261210223131168](image-20261210223131168.png)

很明显 这个redis用户就不对

## 排查redis漏洞原因

/var/lib/redis 这个文件是储存redis数据库的目录，做的是redis持久化数据

这个dump.rdb 文件就是redis数据库拍快照的文件

![image-20261210223606548](image-20261210223606548.png)

这个就是redis数据库的ssh登录密钥泄露了，导致黑客ssh登录上了root用户


