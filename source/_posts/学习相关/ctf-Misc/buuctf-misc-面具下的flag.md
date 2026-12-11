---
title: BUUCTF-Misc-面具下的flag
tags:
  - misc
  - 学习
id: '463'
categories:
  - [学习,ctf,misc]
date: 2022-11-27 21:03:25
---

下载附件，得到一张图片

![](/img/posts/ctf-misc/185-6c3c24.webp)

君の名は

图片题先看属性后lsb，啥都没看出来，用万能的010打开

![](/img/posts/ctf-misc/040-762e09.webp)

康康我发现了什么，看起来藏了个压缩包，这个手动分离不太好操作，于是打开kali，用foremost -T指令进行分离，得到一个压缩包

![](/img/posts/ctf-misc/041-c38c93.webp)

但是他有密码（恼

先010打开，发现是伪加密

![](/img/posts/ctf-misc/042-7daade.webp)

改成00

得到一个vmdk文件，这里显示了在虚拟机能打开

![](/img/posts/ctf-misc/043-819110.webp)

但是我之前实际操作没能正确打开，隐约记得这好像是个磁盘类文件，应该可以用foremost?

好吧并不能，于是我找到了虚拟机的磁盘目录，把这个文件丢了进去，也没弄出来

![](/img/posts/ctf-misc/044-b85003.webp)

等等...我记得好像7-zip能分离它

```
7z x 
```

![](/img/posts/ctf-misc/045-7f0afd.webp)

有两个文件夹

![](/img/posts/ctf-misc/046-149311.webp)

![](/img/posts/ctf-misc/047-9d4cde.webp)

这几把是什么

![](/img/posts/ctf-misc/048-671408.webp)

这个我熟，脑交是吧（？

网站：https://www.splitbrain.org/services/ook

![](/img/posts/ctf-misc/049-eceadb.webp)

咋只有一半

找到另一个文件夹

![](/img/posts/ctf-misc/050-4480ca.webp)

这个好像也是brainfuck

![](/img/posts/ctf-misc/051-17e3d7.webp)

开香槟喽

```
flag{N7F5_AD5_i5_funny!}
```