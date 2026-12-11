---
title: BUUCTF-梅花香之苦寒来
tags:
  - misc
  - 学习
id: '756'
categories:
  - [学习,ctf,misc]
date: 2023-03-02 20:54:28
---

下载附件

![](/img/posts/ctf-misc/108-1f2e8a.webp)

![](/img/posts/ctf-misc/104-40e8b7.webp)

？

![](/img/posts/ctf-misc/105-2ba24b.webp)

这是啥？？？

![](/img/posts/ctf-misc/106-81d2fa.webp)

坐标？

试试matplotlib

```
import matplotlib.pyplot as plt
import numpy as np
x, y = np.loadtxt('./ascii.txt', delimiter=',', unpack=True)
plt.plot(x, y, '.')
plt.show()
```

记得ascii里坐标要把括号都去掉

![](/img/posts/ctf-misc/107-69a7db.webp)

```
flag{40fc0a979f759c8892f4dc045e28b820}
```