---
title: BUUCTF-被偷走的文件
tags:
  - misc
  - 学习
id: '726'
categories:
  - [学习,ctf,misc]
date: 2023-02-25 14:51:24
---

看题目，嗯，流量分析题，打开kali，打开wireshark，下载附件（顺带一提，这时候360提醒我：该文件有密码）

![](/img/posts/ctf-misc/123-8c356c.webp)

嗯....flag.rar啊

使用高级的（？）`foremost -T` 得到压缩包一个，但是有密码

![](/img/posts/ctf-misc/121-aeb8ea.webp)

但是无所谓，直接给他炸了

![](/img/posts/ctf-misc/122-75af8e.webp)

里面就是flag文件

```
flag{6fe99a5d03fb01f833ec3caa80358fa3}
```