---
title: BUUCTF-Misc-神秘龙卷风
tags:
  - misc
  - 学习
id: '347'
categories:
  - [学习,ctf,misc]
date: 2022-11-18 20:49:39
---

下载附件，是个加密的压缩包，我们看眼题目

![](/img/posts/ctf-misc/023-12c78c.webp)

你直接说密码四位数字不行？

暴！力！破！解！

![](/img/posts/ctf-misc/024-fd719f.webp)

密码5463

![](/img/posts/ctf-misc/025-89630c.webp)

这是....啥?

其实是brainfuck（脑交？）[https://www.splitbrain.org/services/ook](https://www.splitbrain.org/services/ook)

![](/img/posts/ctf-misc/026-775328.webp)

```
flag{e4bbef8bdf9743f8bf5b727a9f6332a8}
```