---
title: BUUCTF-Misc-爱因斯坦
tags:
  - misc
  - 学习
id: '318'
categories:
  - [学习,ctf,misc]
date: 2022-11-17 20:51:02
---

下载附件，得到一张图片

![](/img/posts/ctf-misc/062-66fe39.webp)

（smgb）

图片题，老规矩，先看属性再lsp，在发现了这个

![](/img/posts/ctf-misc/012-bec328.webp)

this\_is\_not\_password

意思是不是密码，当然也不是flag，于是010打开

![](/img/posts/ctf-misc/009-a010f8.webp)

康康我找到了什么！

手动分离得到一个压缩包，打开却发现...

![](/img/posts/ctf-misc/010-3116f2.webp)

因为没有其他任何提示，那就只能想到爆破或者伪加密两条路，爆破半天啥都没有，伪加密也没弄出什么来

![](/img/posts/ctf-misc/011-7412dd.webp)

尝试修改伪加密ing

想到了之前的this\_is\_not\_password，说不定是密码?结果还真是...

```
flag{dd22a92bf2cceb6c0cd0d6b83ff51606}
```