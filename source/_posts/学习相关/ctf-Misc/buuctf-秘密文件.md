---
title: BUUCTF-秘密文件
tags:
  - misc
  - 学习
id: '735'
categories:
  - [学习,ctf,misc]
date: 2023-02-26 20:01:30
---

下载附件，流量分析题，打开kali用小鲨鱼打开（不得不提一嘴，360说这玩意有密码）

分析TCP流，看看他说了什么

![](/img/posts/ctf-misc/109-ad5ab5.webp)

思考，拿foremost进行一波分离，拿到一个压缩包，但是有密码

![](/img/posts/ctf-misc/110-05b5e4.webp)

咕咕咕？咕咕咕咕咕咕！

```
flag{d72e5a671aa50fa5f400e5d10eedeaa5}
```