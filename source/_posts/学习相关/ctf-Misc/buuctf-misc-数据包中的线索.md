---
title: BUUCTF-Misc-数据包中的线索
tags:
  - misc
  - 学习
id: '372'
categories:
  - [学习,ctf,misc]
date: 2022-11-25 21:02:33
---

下载附件，看名字就知道是流量分析题，打开kali，打开wireshark

![](/img/posts/ctf-misc/029-1a2d0c.webp)

对HTTP流进行追踪

![](/img/posts/ctf-misc/030-67b1c2.webp)

嘶...看起来像base64转图片

![](/img/posts/ctf-misc/031-1054cb.webp)

我去，路飞

```
flag{209acebf6324a09671abc31c869de72c}
```