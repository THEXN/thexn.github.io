---
title: BUUCTF-Misc-二维码
tags:
  - misc
  - 学习
id: '155'
categories:
  - [学习,ctf,misc]
date: 2022-11-11 21:41:31
---

下载附件，解压得一个二维码

![](/img/posts/ctf-misc/144-9a183b.png)

进行在线扫描显示：secret is here（译：秘密就在这里）

![](/img/posts/ctf-misc/139-576efa.webp)

这时候先尝试是否有lsb隐写，图片用StegSolve打开，查看通道无果。于是我搬出了万能的010

![](/img/posts/ctf-misc/140-e4d7f5.webp)

很明显的看到了PK，说明里面藏了个压缩包，把PK前面的全删除，保存

![](/img/posts/ctf-misc/141-aceadf.webp)

得到一个加密了的压缩包，不是伪加密，尝试暴力破解，根据内部文件名，4number，也就是四位数密码

![](/img/posts/ctf-misc/142-464a3b.webp)

得到密码7639，

![](/img/posts/ctf-misc/143-168164.webp)

```
flag{vjpw_wnoei}
```