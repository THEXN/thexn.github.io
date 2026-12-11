---
title: BUUCTF-Misc-LSB
tags:
  - misc
  - 学习
id: '201'
categories:
  - [学习,ctf,misc]
date: 2022-11-13 20:55:38
---

下载附件，题目明明白白的提示了你是老色逼（lsb）隐写

![](/img/posts/ctf-misc/158-a816b8.webp)

那么就StegSolve打开

![](/img/posts/ctf-misc/159-b3b90e.webp)

上面的通道有很明显的问题

![](/img/posts/ctf-misc/160-ccb70d.webp)

果然，有张图片藏在里面了，Save bin保存为png图片

![](/img/posts/ctf-misc/161-ddb70f.webp)

得到一张二维码，扫描得到cumtctf{1sb\_i4\_s0\_Ea4y}

```
flag{1sb_i4_s0_Ea4y}
```