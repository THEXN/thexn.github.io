---
title: BUUCTF-Misc-你竟然赶我走
tags:
  - misc
  - 学习
id: '164'
categories:
  - [学习,ctf,misc]
date: 2022-11-13 19:47:51
---

下载附件，得到一张图片biubiu.jpg

![](/img/posts/ctf-misc/146-09425e.webp)

图片题第一步是查看属性，无果，lsb隐写，也没有，那么接下来用010打开，拉到最后面

![](/img/posts/ctf-misc/147-2cb220.webp)

轻易地发现了flag

```
flag{stego_is_s0_bor1ing}
```