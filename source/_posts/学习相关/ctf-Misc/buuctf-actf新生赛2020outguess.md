---
title: BUUCTF-[ACTF新生赛2020]outguess
tags: [学习,ctf,misc]
id: '761'
categories:
  - [学习,ctf,misc]
date: 2024-03-01 20:08:43
---

下载附件，文件有点多

![](/img/posts/ctf-misc/063-3ba206.webp)

一个一个来看吧

tmp\\huhuhu\\.\_flag.txt:

```
    Mac OS X               2   ?      ?                                      ATTR       ?   ?   <                  ?   <  com.apple.quarantine q/0081;5e60c672;Chrome;5607DE04-806B-4C94-87EC-A563A75AD25C 
```

tmp\\huhuhu\\.\_mmm.txt:

![](/img/posts/ctf-misc/064-eef2ed.webp)

?这两不是一个样吗

flag.txt

```
flag在哪？
你Guess一下啊！
```

看题目可知这题需要outguess，但是我们不知道密码是什么

mmm.jpg

![](/img/posts/ctf-misc/068-f024e4.webp)

继续看，下面有其他文件是重复的，不写进来了

![](/img/posts/ctf-misc/065-ea4aa0.webp)

![](/img/posts/ctf-misc/066-e49c7e.webp)

社会主义核心价值观加密/解密

```
abc
```

不是压缩包的密码，想必是outguess的密码

```
outguess -k "abc" -r mmm.jpg mmm.txt
```

![](/img/posts/ctf-misc/067-a5684e.webp)

```
flag{gue33_Gu3Ss!2020}
```

等等？那压缩包里面加密的flag.txt是什么？

试了一下，是个伪加密，内容和上面flag.txt的文件一样