---
layout: post
---

[NocoCRM](https://github.com/nocobase/NocoCRM/tree/main) is an AI driven system while [FN OS](https://fnnas.com) is a nice NAS system, there are many methods to get it working, I perfer to Docker.

## Install with Docker

```
# 1. 创建目录
mkdir /vol1/1000/docker/nocobase # create home for nococrm

# 2. 下载脚本到当前目录
curl -fsSL -o install-nococrm.sh https://raw.githubusercontent.com/nocobase/NocoCRM/main/scripts/get-nococrm/install.sh

# 3. 赋予执行权限
chmod +x install.sh

# 4. 设置安装根目录 + 传入 host/origin 参数，执行本地脚本
sudo NOCOCRM_HOME=/vol1/1000/docker/nocobase \
  /vol2/1000/docker/install-nococrm.sh \
  --host 0.0.0.0 \
  --origin http://<你的服务器局域网IP>:13000

# 5. 服务器防火墙放开TCP 13000端口
# 6. 浏览器登陆 http://<你的服务器局域网IP>:13000 /
  用户名/密码在第四步安装完成后的提示里面。
```
