# VLStream CMS

VLStream CMS 是一套单租户视频管理控制台。登录后可按权限管理设备、查看事件，并在业务页面使用 AI 助手。

**[下载 v0.1.0 安装包](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-v0.1.0.zip)** · [SHA-256 校验文件](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-v0.1.0.zip.sha256) · [安装指南与常见问题](INSTALL.md)

请下载 Releases 中的 `VLStream-CMS-v0.1.0.zip`。GitHub 自动生成的 `Source code` 压缩包不含可部署服务。

## 首次登录

| 项目 | 使用说明 |
| --- | --- |
| 控制台地址 | 在运行 Docker 的电脑上打开 [http://127.0.0.1:8088/bus/vls-ui/](http://127.0.0.1:8088/bus/vls-ui/)，点击右上角的「登录」 |
| 管理员账号 | `admin` |
| 初始密码 | 打开解压目录下的 `private/admin-password.txt`，复制文件中的密码。密码由初始化脚本随机生成，每套安装各不相同。 |

首次登录后，点击右上角的用户名，选择「个人设置」→「修改密码」。退出并用新密码登录成功后，删除临时密码文件 `private/admin-password.txt`，保留 `private/` 中的其他文件。

## 全新安装

准备支持 SM2 的 Node.js 22 或 24，以及启用 Linux 容器的 Docker 和支持 `include`、`--wait` 的 Docker Compose。首次启动需要联网拉取镜像。

完整解压安装包，在含有 `compose.yaml` 的目录运行以下命令。

```sh
node initialize.mjs
docker compose config -q
docker compose up -d --wait --wait-timeout 900
docker compose ps
```

等 `mysql`、`redis`、`backend` 和 `frontend` 都显示 `healthy` 后，按上面的步骤登录。**仅在全新安装时运行一次 `node initialize.mjs`**，请勿上传初始化后的目录。

默认仅允许本机访问。远程访问、端口调整和密码文件排查见[安装指南](INSTALL.md)。在线 AI 需要配置 OortCloud 接入参数并获得模型授权，视频播放需要另行接入 WVP 和 ZLMediaKit。
