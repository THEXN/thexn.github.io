---
title: BUUCTF-Misc-大白
tags:
  - misc
  - 学习
id: '170'
categories:
  - [学习,ctf,misc]
date: 2022-11-13 20:05:42
---

下载附件，得到一个大白(●—●)

![](/img/posts/ctf-misc/148-867116.webp)

甚至不需要CRC爆破，一眼就感觉到这个图片少一截，马上用010打开，010也提示CRC不对劲，我们同时看到上方我用绿色标记出来的16个数

![](/img/posts/ctf-misc/145-be14ce.webp)

这其中，前8个数与宽度有关，后8个数与高度有关，一般通过修改前8位的后四位和后8位的后四位来改变高宽，这里明显是高度被修改了，我将后8位的后四位改成0200，保存

![](/img/posts/ctf-misc/149-78b427.webp)

```
flag{He1l0_d4_ba1}
```