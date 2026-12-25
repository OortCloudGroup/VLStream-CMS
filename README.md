# VLStream CMS

VLStream CMS 是一套单租户视频管理控制台。登录后可按权限管理设备、查看事件，并在业务页面使用 AI 助手。

## Windows 桌面版

**[下载 Windows 10 / 11 x64 一键安装包](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.2/VLStream-CMS-Desktop-0.1.2-win-x64.exe)** · [SHA-256](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.2/VLStream-CMS-Desktop-0.1.2-win-x64.exe.sha256) · [安装与使用](INSTALL.md#桌面版)

1. 双击 EXE，点击「立即安装」。系统盘需预留至少 6 GB。程序自带运行环境和数据库，无需安装 Docker、Java 或 Node.js。
2. 首次启动设置本机管理员密码。等初始化完成，在 AI 首页点击「登录」，输入账号 `admin` 和刚设置的密码。
3. 以后从桌面或开始菜单打开 VLStream CMS。各电脑的数据独立，卸载会保留本机数据。

桌面版的控制台在应用窗口中打开。下方的端口、命令和随机密码文件只适用于 Docker 部署。默认使用内置设备库和媒体服务，无需手动填写 WVP 地址。实际视频需要摄像机和正确的接入参数。收费算力需另行授权。

**使用在线 AI**　用本机管理员登录后，点击右上角 **OortCloud → 登录 OortCloud**。在独立窗口登录并确认授权，返回后可在右上角查看账号与用量。默认无需手填应用密钥。在 AI 首页或工作台底部的助手里输入「本机共有多少台设备？」即可测试。使用在线 AI 可能消耗账号额度。

**已经登录却没有回复**　进入「大模型管理」检查授权、启用的 API 令牌和模型是否可用。首次授权会核对账号的模型目录。已选模型下线时，请重新选择并测试连接。

**从 0.1.0 或 0.1.1 升级**　先完全退出应用，备份 `%LOCALAPPDATA%\VLStream CMS\Instance`，再运行 0.1.2 安装程序，点击「重新安装」。用原账号、密码登录。进入「设备管理 → VLStream 协议」可查看媒体状态，把鼠标移到设备行上可看到操作按钮。进入「事件管理 → 主动安全」可切换事件状态。未接入设备或事件源时，列表为空。

## Docker 部署包

**[下载 v0.1.0 Docker 部署包](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-v0.1.0.zip)** · [SHA-256 校验文件](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-v0.1.0.zip.sha256) · [安装指南与常见问题](INSTALL.md)

请下载 Releases 中的 `VLStream-CMS-v0.1.0.zip`。GitHub 自动生成的 `Source code` 压缩包不含可部署服务。

### Docker 版首次登录

| 项目 | 使用说明 |
| --- | --- |
| 控制台地址 | 在运行 Docker 的电脑上打开 [http://127.0.0.1:8088/bus/vls-ui/](http://127.0.0.1:8088/bus/vls-ui/)，点击右上角的「登录」 |
| 管理员账号 | `admin` |
| 初始密码 | 打开解压目录下的 `private/admin-password.txt`，复制文件中的密码。密码由初始化脚本随机生成，每套安装各不相同。 |

首次登录后，点击右上角的用户名，选择「个人设置」→「修改密码」。退出并用新密码登录成功后，删除临时密码文件 `private/admin-password.txt`，保留 `private/` 中的其他文件。

### Docker 版全新安装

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
