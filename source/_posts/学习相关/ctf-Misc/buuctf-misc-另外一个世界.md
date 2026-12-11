---
title: BUUCTF-Misc-另外一个世界
tags:
  - misc
  - 学习
id: '343'
categories:
  - [学习,ctf,misc]
date: 2022-11-18 20:09:41
---

下载附件，得到一张图片

![](/img/posts/ctf-misc/186-a9c419.webp)

又是图片题啊（思索）

![](/img/posts/ctf-misc/016-ad3123.webp)

康康我发现了什么！一串二进制！

01组合能是什么？摩斯码/2进制转换

当时没想到，后面做了同样类型的题才知道方法

![](/img/posts/ctf-misc/017-e91a88.webp)

先转16进制

![](/img/posts/ctf-misc/018-fb05b7.webp)

再转到ascii

**转换网站：[https://coding.tools/cn/hex-to-ascii](https://coding.tools/cn/hex-to-ascii)**

```
flag{koekj3s}
```