---
title: BUUCTF-Misc-隐藏的钥匙
tags:
  - misc
  - 学习
id: '322'
categories:
  - [学习,ctf,misc]
date: 2022-11-17 21:34:49
---

下载附件，得到一张图片

![](/img/posts/ctf-misc/132-1e5f17.webp)

看属性，看是不是lsb，都不行，010打开，搜索flag

![](/img/posts/ctf-misc/015-02c0c6.webp)

再base64解码得到flag

```
flag{377cbadda1eca2f2f73d36277781f00a}
```