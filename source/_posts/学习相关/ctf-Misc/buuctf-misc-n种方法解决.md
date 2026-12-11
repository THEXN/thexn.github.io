---
title: BUUCTF-Misc-N种方法解决
tags:
  - misc
  - 学习
id: '177'
categories:
  - [学习,ctf,misc]
date: 2022-11-13 20:15:35
---

下载附件，得到一个KEY.exe，第一反应是自己是不是打开了逆向题，果然无法运行。

在Misc的exe，你这exe正不正经呐？

于是，拿010打开后发现一串base64

![](/img/posts/ctf-misc/164-210aaf.webp)

根据上面的：data:image/jpg想到，应该是base64转图片

于是找了个base64转图片的网站：https://tool.jisuapi.com/base642pic.html，得到一张二维码

![](/img/posts/ctf-misc/163-311ddc.webp)

![](/img/posts/ctf-misc/162-624465.webp)

```
flag{dca57f966e4e4e31fd5b15417da63269}
```