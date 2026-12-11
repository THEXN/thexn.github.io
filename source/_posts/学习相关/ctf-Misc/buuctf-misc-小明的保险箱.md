---
title: BUUCTF-Misc-小明的保险箱
tags:
  - misc
  - 学习
id: '316'
categories:
  - [学习,ctf,misc]
date: 2022-11-17 20:23:58
---

下载附件，得到一张图片

![](/img/posts/ctf-misc/135-aca738.webp)

![](/img/posts/ctf-misc/005-6e850e.webp)

这不就是010打开分离压缩包最后直接爆破吗？

但是实际操作发现，根本不知道哪个是文件头

![](/img/posts/ctf-misc/006-4a0fef.webp)

于是我打开了kali，使用foremost对其进行分离

![](/img/posts/ctf-misc/007-1159e8.webp)

然后就密码爆破

![](/img/posts/ctf-misc/008-46aa01.webp)

密码7869

```
flag{75a3d68bf071ee188c418ea6cf0bb043}
```