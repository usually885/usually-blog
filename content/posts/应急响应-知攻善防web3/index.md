+++
date = '2026-12-13T18:30:00+08:00'
draft = false
title = '应急响应-知攻善防web3'
+++

解题文章推荐：https://developer.cloud.tencent.com/article/2485819
https://blog.csdn.net/qq_53795838/article/details/159381347

登录 

administrator / xj@123456

## 通过条件

1.攻击者的两个ip地址

2.攻击者隐藏用户名称

3.三个攻击者留下的flag

### 攻击者ip地址

Apache日志分析，查看攻击者ip

很明显是

192.168.75.129 

192.168.75.130

### 攻击者隐藏的用户名称

很明显 多了一个hack6618$用户

修改用户密码 然后登录该用户账号 进去看看留下了一些什么东西

```
net user hack6618$ 123@qq.com
```

修改了用户账号密码 然后去登录看看

![image-20261213212132348](image-20261213212132348.png)

登录上来就看到一个webshell后门

### 攻击者留下的3个flag

还有个system.bat程序 ，编辑文件打开 直接找到一个flag，还有就是看到大概就是这个bat程序给webshell写入了网站目录 导致后门

![image-20261213212419015](image-20261213212419015.png)

flag{888666abc}

**查看windows系统计划任务**

```
taskschd.msc
```

![image-20261213213059818](image-20261213213059818.png)

直接找到flag， 并且 这个getshell&flag任务 打开操作就能看到执行了那个bat程序 所有攻击者是这样能创建的webshell后门

flag{zgsfsys@sec}

**第三个flag** web应用flag

登录回admin账户 然后开启小皮 看看web应用

这个web应用是Z-Blog PHP

尝试搜索应用看看漏洞相关的 ，admin账户应该不是弱密码

https://bbs.zblogcn.com/thread-83419.html   使用nologin这个工具 然后上传到网站根目录 直接进行管理员账户登录

这个使用nologin进行密码忘记  然后重置密码

这个这是其中一中方式去完成管理员登录 查看用户的方式

![image-20261213220410171](image-20261213220410171.png)

**通过连接web数据库来查看用户信息**

查看**Z-BlogPHP** 博客程序的数据库配置文件

![image-20261213214835103](image-20261213214835103.png)

因为这个靶机上根本没有mysql，需要根据小皮上的mysql程序来启动mysql

![image-20261213220818112](image-20261213220818112.png)

然后来进行查询zbp_member表 来找到第三个flag

flag{H@Ck@sec}

