---
title: BUUCTF-Misc-九连环
tags:
  - misc
  - 学习
id: '466'
categories:
  - [学习,ctf,misc]
date: 2022-11-27 21:27:36
---

下载附件，得到一张图片

![](/img/posts/ctf-misc/133-9a5197.webp)

先看属性，没有，lsb，没有。010打开

![](/img/posts/ctf-misc/052-9dfeab.webp)

嗯？

打开kali，foremost分离

![](/img/posts/ctf-misc/053-d47553.webp)

但是他被锁了

![](/img/posts/ctf-misc/054-c65908.webp)

孩子文件打不开，多半是伪加密吧

![](/img/posts/ctf-misc/055-57c444.webp)

解压出来一张图片加一个压缩包，压缩包内有个flag.txt，那么按道理压缩包密码就呆在图片里

![](/img/posts/ctf-misc/171-90fe2c.webp)

这是解压出来的图片

这个采用了steghide隐写，我也不知道原理但是知道用法

```
steghide extract -sf test.jpg -p 123456
#-sf  参数
#test.jpg  图片名称
#-p 密码参数，后面空格跟密码，无密码可不加参数，回车就好
分离
```

我们用`steghide extract -sf good-已合并.jpg`

![](/img/posts/ctf-misc/056-703648.webp)

...？有没有一种可能，我不知道他是什么编码，不过有`bV1g6t5wZDJif^J7`就够了？

![](/img/posts/ctf-misc/057-af0698.webp)

果然密码就是`bV1g6t5wZDJif^J7`

```
flag{1RTo8w@&4nK@z*XL}
```