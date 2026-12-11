---
title: BUUCTF-Misc-假如给我三天光明
tags:
  - misc
  - 学习
id: '349'
categories:
  - [学习,ctf,misc]
date: 2022-11-18 21:30:51
---

下载附件，得到一张图片和一个music压缩包，有密码，那密码应该藏在图片里，于是看图片

![](/img/posts/ctf-misc/187-e81fa9.webp)

海伦·凯勒？盲文加密√

![](/img/posts/ctf-misc/188-fd127e.webp)

对照得到：kmdonowg

![](/img/posts/ctf-misc/027-d203b3.webp)

手搓莫斯码：

```
-.-. - ..-. .-- .--. . .. ----- ---.. --… …-- ..--- ..--.. ..--- …-- -.. --..
```

![](/img/posts/ctf-misc/028-7f5129.webp)

直接填没用，先去掉ctf再全改小写

```
flag{wpei08732?23dz}
```