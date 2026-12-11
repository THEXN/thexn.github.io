---
title: BUUCTF-Misc-刷新过的图片
tags:
  - misc
  - 学习
id: '617'
categories:
  - [学习,ctf,misc]
date: 2023-01-10 13:50:55
---

这个题目的标题很重要，明示你是F5隐写（为什么？刷新不是就是F5的意思？）

下载附件，得到一张图片

![](/img/posts/ctf-misc/126-383cfd.webp)

好几把帅！

既然是图片题，那就按照图片题的思路来进行，当然，这题要使用F5隐写

```
java Extract 图片的绝对路径 -p 密码
```

这时候就会有小伙伴疑惑了，密码是什么？

嗯？难道就不能是没有密码吗？

分离出来的文件是这个

![](/img/posts/ctf-misc/101-2d88d4.webp)

打开后就知道接下来该怎么操作了，将后缀改为zip，再次打开发现是伪加密

![](/img/posts/ctf-misc/102-da3c92.webp)

修改好后解压打开，得到flag

```
flag{96efd0a2037d06f34199e921079778ee}
```