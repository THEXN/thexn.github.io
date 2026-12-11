---
title: BUUCTF-Misc-被劫持的神秘礼物
tags:
  - misc
  - 学习
id: '615'
categories:
  - [学习,ctf,misc]
date: 2023-01-10 13:37:00
---

题目很关键

![](/img/posts/ctf-misc/124-f58407.webp)

下载附件，拿到一个流量包，丢到kali里面去

![](/img/posts/ctf-misc/125-e10496.webp)

根据提示，将账号密码串在一起，即

```
adminaadminb
```

然后是32位小写MD5哈希得到flag

```
flag{1d240aafe21a86afc11f38a45b541a49}
```