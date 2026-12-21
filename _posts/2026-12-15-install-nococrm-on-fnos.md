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
  /vol2/1000/docker/install.sh \
  --host 0.0.0.0 \
  --origin http://<你的服务器局域网IP>:13000

# 5. 服务器防火墙放开TCP 13000端口
# 6. 浏览器登陆 http://<你的服务器局域网IP>:13000 /
  用户名/密码在第四步安装完成后的提示里面。
```

The default user is admin (admin@example.com), you can change it in `install.sh` before installation.

## Update & Backup

通过 Docker 方式安装的 NocoCRM，官方推荐的更新方式非常直接：**重新运行一次安装脚本**。脚本会自动处理数据备份、拉取新版本并完成数据库迁移。

### 🔄 方式一：更新到最新版本（推荐）

既然你的 `install.sh` 已经下载到服务器本地，并且安装路径是 `/vol2/1000/docker/nocobase`，那么更新命令与你之前安装时的命令**几乎完全一样**，只需再次执行：

```bash
NOCOCRM_HOME=/vol1/1000/docker/nocobase \
  /vol2/1000/docker/install.sh \
  --host 0.0.0.0 \
  --origin http://<你的服务器局域网IP>:13000
```

**这个命令会自动完成以下操作**：
1. 将当前 `data/` 目录（包含数据库和上传文件）备份到 `backups/` 目录下，并保留最近三份备份。
2. 拉取 NocoCRM 的最新镜像。
3. 启动新版本，新版本在启动时会自动执行数据库迁移。
4. 你之前的设置、配置（`.env` 和 `config/config.yml`）以及数据都会保留不变。

### 🎯 方式二：更新到指定版本

如果你不想直接跳到最新版，而是希望更新到某个特定版本（例如出于稳定性考虑），只需在命令中加上 `--version` 参数：

```bash
NOCOCRM_HOME=/vol1/1000/docker/nocobase \
  /vol2/1000/docker/install.sh \
  --host 0.0.0.0 \
  --origin http://<你的服务器局域网IP>:13000 \
  --version 1.0.0-beta.103
```
将 `1.0.0-beta.103` 替换为你想要安装的具体版本号。如果之后想重新跟随最新版本，可以使用 `--version latest`。

### 💡 注意事项与备份

- **升级前手动备份**：虽然脚本会自动备份，但在生产环境中，**建议在升级前手动备份整个 `/vol1/1000/docker/nocobase/` 目录**（至少包含 `.env`、`config/config.yml` 和 `data/`），以防万一。
- **离线/内网环境升级**：如果服务器完全无法访问互联网，官方提供的思路是：先在能联网的机器上拉取新镜像并导出，再传输到内网服务器导入；如果使用了插件，还需要备份并覆盖 `storage/plugins` 目录。
- **升级后验证**：更新完成后，建议登录系统检查核心功能（如登录、数据读写、自定义页面等）是否正常，并查看日志确认没有报错：
  ```bash
  docker compose -f /vol1/1000/docker/nocobase/compose.yml logs --tail=100 nococrm
  ```
