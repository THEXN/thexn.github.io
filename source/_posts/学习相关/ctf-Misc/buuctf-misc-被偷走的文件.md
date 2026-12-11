---
title: BUUCTF-Misc-被偷走的文件
tags:
  - misc
  - 学习
id: '623'
categories:
  - [学习,ctf,misc]
date: 2023-01-10 15:29:13
---

下载附件，流量分析题，丢到kali里面去，foremost能分离出一个压缩包，但是...

![](/img/posts/ctf-misc/121-aeb8ea.webp)

看起来不像是伪加密，暴力破解一手

![](/img/posts/ctf-misc/122-75af8e.webp)

解压打开就得到flag

```
flag{6fe99a5d03fb01f833ec3caa80358fa3}
```