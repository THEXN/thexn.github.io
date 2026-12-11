---
title: BUUCTF-菜刀666
tags:
  - misc
  - 学习
id: '737'
categories:
  - [学习,ctf,misc]
date: 2023-02-26 20:41:00
---

下载附件，流量分析题，丢到小鲨鱼里面看看

![](/img/posts/ctf-misc/113-218517.webp)

![](/img/posts/ctf-misc/115-5c7b9e.webp)

感觉是藏了个文件

![](/img/posts/ctf-misc/116-8081d0.webp)

这里非常的突兀

FFD8？把这里单独拎出来弄个文件

![](/img/posts/ctf-misc/117-d9b89c.webp)

jpg文件？

![](/img/posts/ctf-misc/118-b4e753.webp)

```
Th1s_1s_p4sswd_!!!
```

foremost分离到一个压缩包

![](/img/posts/ctf-misc/114-9bc1ed.webp)

well，you need passwd！

密码就是上面图片的

```
flag{3OpWdJ-JP6FzK-koCMAK-VkfWBq-75Un2z}
```

后来才知道，菜刀是一类题，有兴趣的可以看看这篇文章：

[Webshell工具的流量特征分析（菜刀，蚁剑，冰蝎，哥斯拉）](https://blog.csdn.net/qq_53577336/article/details/125048353)