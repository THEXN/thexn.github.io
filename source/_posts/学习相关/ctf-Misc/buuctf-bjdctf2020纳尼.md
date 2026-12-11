---
title: BUUCTF-[BJDCTF2020]纳尼
tags:
  - misc
  - 学习
id: '754'
categories:
  - [学习,ctf,misc]
date: 2023-03-02 20:28:14
---

下载附件，一个txt一个gif

txt写的是：`咦！这个文件怎么打不开？`

我估计是出题老哥改了文件头啥的，010打开看看

![](/img/posts/ctf-misc/078-816246.webp)

果然，把GIF的头文件补好

![](/img/posts/ctf-misc/079-6a8bfc.gif)

```
Q1RGe3dhbmdfYmFvX3FpYW5nX2lzX3NhZH0==
```

```
转换后为：CTF{wang_bao_qiang_is_sad}
```

```
flag{wang_bao_qiang_is_sad}
```