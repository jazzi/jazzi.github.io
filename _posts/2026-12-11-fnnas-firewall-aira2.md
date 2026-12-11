---
layout: post
---

飞牛fnnas is a debian-based NAS operating system, its built-in firewall has some tricky that need special attention, or Aria2 or other downloader will be limited or blocked and show erros as below:

## 状态：解析中

The built-in downloader is based on qtbittorrent, the status stuck at "解析中" and do not proceed or even download, once firewall turned off, it will back to work.

Famous downloader has similar problem too even the following two optinos are set in .aria2/aria2.conf:

```
listen-port=6881
dht-listen-port=6771
```

Port 6881 is TCP while 6771 is TCP, both are set and allowed in the firewall, but still the speed is lower than 10KB, once firewall turned off, it speeds up very quickly.

So what's the problem?

## Out policy

The default out policy for firewall should be allowed, if set to blocked, you will have above problems.
