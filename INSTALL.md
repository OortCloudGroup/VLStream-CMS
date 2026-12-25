# VLStream CMS 单租户安装指南

适用于 [v0.1.0](https://github.com/OortCloudGroup/VLStream-CMS/releases/tag/v0.1.0) 全新安装。已有部署请先备份配置与数据卷，避免在原目录重新初始化。

## 桌面版

**[下载 Windows x64 安装程序](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-Desktop-0.1.0-win-x64.exe)** · [SHA-256 校验文件](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-Desktop-0.1.0-win-x64.exe.sha256)

- 适用于 Windows 10 / 11 x64。每个 Windows 用户独立运行，系统盘请至少预留 4 GB。安装包内置桌面窗口、控制台、Java 服务、MySQL、Redis 和 Node.js，无需另装 Docker 或其他开发工具。
- 双击 EXE，点击「立即安装」。首次启动时自己设置管理员密码，等本机数据库准备好，在 AI 首页点击「登录」，输入账号 `admin` 和刚设置的密码。桌面版没有统一初始密码。
- 退出应用后，本机服务会自动停止。卸载保留数据，重装请使用原密码。数据目录为 `%LOCALAPPDATA%\VLStream CMS\Instance`。请勿分享此目录。
- 视频接入、设备消息和在线 AI 需另配 WVP、媒体服务、MQTT 及 OortCloud 模型授权。打开窗口顶部的 ⓘ 查看本机配置说明。
- 此 EXE 未签名，Windows 可能显示未知发布者提示。请核对下载来源和 SHA-256。已在 Windows 10 x64 实测，尚未在独立 Windows 11 电脑验收。

如需改密，点击右上角的用户名，选择「个人设置」→「修改密码」。备份前先退出程序，再复制完整的 `Instance` 目录。卸载请在 Windows 设置中找到「VLStream CMS」，选择卸载。

在顶部信息按钮中选择「打开数据目录」，可编辑 `integrations.json`。视频服务地址填入 `WVP_ORIGIN`，媒体地址按现场填写 `VLSTREAM_ZLM_BASE_URL`、`CAMERA_RTC_ORIGIN`。平台管理员提供 `CMS_PLATFORM_APP_ID` 和 `CMS_PLATFORM_SECRET_KEY` 后还需登录 OortCloud 并授权模型。配置修改后请退出并重新启动应用。

如首次启动失败，请通过「打开日志目录」检查数据库、缓存和后端日志。对外反馈问题前请移除日志中的个人信息和凭据。

## Docker 版

以下命令和 `private/admin-password.txt` 只适用于 ZIP 部署包。

### 1. 下载并解压

1. 安装 Docker，启用 Linux 容器。确认 Docker Compose 支持 `include` 和 `--wait`，宿主机已安装支持 SM2 的 Node.js 22 或 24。
2. 下载 [VLStream-CMS-v0.1.0.zip](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-v0.1.0.zip) 和[对应的 SHA-256 校验文件](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.0/VLStream-CMS-v0.1.0.zip.sha256)。GitHub 的 `Source code` 压缩包不含部署程序。
3. 比对 ZIP 的 SHA-256 与校验文件中的值。Windows PowerShell 可用 `Get-FileHash .\VLStream-CMS-v0.1.0.zip -Algorithm SHA256`，Linux 可在两个文件所在的目录运行 `sha256sum -c VLStream-CMS-v0.1.0.zip.sha256`。
4. 完整解压，进入同时包含 `compose.yaml` 和 `initialize.mjs` 的目录。下文中的文件路径都以这个目录为起点。

### 2. 初始化并启动

确认本机端口 `8088` 可用，首次启动需要联网拉取镜像。逐条执行以下命令，遇到错误时先解决再继续。

```sh
node initialize.mjs
docker compose config -q
docker compose up -d --wait --wait-timeout 900
docker compose ps
```

初始化脚本只需执行一次。它在本机生成管理员密码、登录密钥和服务配置。请限制 `.env` 与 `private/` 的访问权限，不要把初始化后的目录重新打包上传。

首次启动需要建表和迁移数据，可能要等几分钟。确认 `mysql`、`redis`、`backend`、`frontend` 四项均为 `healthy` 后再登录。

### 3. 登录并修改密码

1. 在安装 Docker 的电脑上打开 [http://127.0.0.1:8088/bus/vls-ui/](http://127.0.0.1:8088/bus/vls-ui/)，点击右上角的「登录」。
2. 输入管理员账号 `admin`。初始密码保存在本机的 `private/admin-password.txt`，请复制文件内容，勿填写文件路径。首次初始化前，压缩包里没有这个文件。
3. 点击右上角的用户名，选择「个人设置」→「修改密码」，输入初始密码并设置新密码。
4. 退出后用新密码重新登录。确认成功后删除 `private/admin-password.txt`，保留 `private/20-admin.sql` 和其他配置。修改密码后，临时文件不会更新为新密码。

在自己的终端查看初始密码时，任选一种方式。请勿在共享屏幕、截图或问题反馈中展示密码。

| 系统 | 在安装目录中运行 |
| --- | --- |
| Windows PowerShell | `Get-Content -LiteralPath .\private\admin-password.txt` |
| Linux / macOS | `cat ./private/admin-password.txt` |

### 4. 常见问题

**打开首页只看到对话框，如何进入菜单？**

访客可先输入问题。点击「登录」或尝试发送后进入登录页。登录成功后会出现有权访问的菜单，保留的草稿需手动发送。使用在线助手还需要配置平台接入参数、登录 OortCloud 并获得模型授权。视频接入需另配 WVP 和 ZLMediaKit，详见安装包内的 `README.zh-CN.md`。

**找不到密码文件，或者初始化提示配置已存在，怎么办？**

先确认当前目录中有 `compose.yaml`，并核对初始化是否成功。如果是已有部署，请使用当前管理员密码。初始化脚本检测到已有配置时会停止，不能用来重置密码。请勿删除已有配置或数据卷来重试。

**本机打不开控制台，怎么办？**

先运行 `docker compose ps` 检查服务状态，再用 `docker compose logs --tail=80 backend mysql frontend redis` 查看异常。分享日志前请移除账号、密码和令牌。如需改端口，修改 `.env` 中的 `CMS_HTTP_PORT`，再执行 `docker compose up -d --wait --wait-timeout 900`，并将访问地址里的 `8088` 换成新端口。

**安装在服务器上，为什么自己的电脑打不开这个地址？**

`127.0.0.1` 始终指向当前电脑，默认仅能从部署主机访问。需要远程访问时，在部署主机配置 HTTPS 反向代理，将整个 `/bus/` 路径及 WebSocket 转发到本机入口，再用配置好的域名访问 `/bus/vls-ui/`。请保持数据库与缓存端口仅在私有网络内可用。

**日常如何停机和恢复？**

在安装目录运行 `docker compose stop` 暂停，用 `docker compose start` 恢复。保留原配置和数据卷，不需要再次运行初始化脚本。

[返回仓库首页](README.md)
