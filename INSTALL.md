# VLStream CMS 单租户安装指南

Windows 桌面版请使用 [v0.1.1](https://github.com/OortCloudGroup/VLStream-CMS/releases/tag/v0.1.1)，Docker 版请使用 [v0.1.0](https://github.com/OortCloudGroup/VLStream-CMS/releases/tag/v0.1.0)。升级前请备份配置与数据。

## 桌面版

**[下载 Windows 10 / 11 x64 一键安装包](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.1/VLStream-CMS-Desktop-0.1.1-win-x64.exe)** · [SHA-256](https://github.com/OortCloudGroup/VLStream-CMS/releases/download/v0.1.1/VLStream-CMS-Desktop-0.1.1-win-x64.exe.sha256)

Windows 10 / 11 x64 · 单租户 · 当前 Windows 用户独立安装

运行安装程序，点击「立即安装」。程序会在桌面与开始菜单添加快捷方式。安装前请在系统盘预留至少 6 GB，运行时还需为业务数据留出空间。桌面版内置业务服务、设备服务、媒体服务、数据库与缓存，无需另装 Docker、浏览器、Java 或 Node.js。

从 0.1.0 升级时，请先退出旧版并备份本机数据目录，再运行新版 EXE，选择「重新安装」。已有账号、密码和业务数据会保留。升级后首次启动自动创建独立的设备库。双击桌面的 **VLStream CMS** 即可打开，无需在浏览器中输入网址。

### 首次启动

首次启动请设置本机管理员密码并妥善保管。等待数据库初始化完成后，在 AI 首页点击「登录」，输入账号 `admin` 和刚设置的密码。密码由本人设置，桌面版没有预设密码，也不会生成明文密码文件。

登录后可从顶部切换 AI 首页和工作台，或从业务菜单进入设备、事件等页面。管理员可从右上角用户名进入「个人设置」修改密码。窗口关闭时程序会停止本机服务，请等待退出后再重新安装。

### 数据和外部服务

- 程序安装到 `%LOCALAPPDATA%\Programs\VLStream CMS`，业务数据位于 `%LOCALAPPDATA%\VLStream CMS\Instance`。不同电脑或 Windows 用户之间不会自动同步。
- 本机数据目录中的 `integrations.json` 用于外部服务配置。进入主窗口后点击顶部信息按钮可打开此目录。修改后退出并重新启动。不要上传此目录、日志或密钥。
- 默认自动启动本机 WVP 和 ZLMediaKit。打开「设备管理 → VLStream 协议」检查绿色媒体状态。新安装尚未接入设备，数量为 0。在 RTSP 设备列表中，把鼠标移到目标设备行上可看到「播放」等操作。可以点击左侧空白树提示新增区域。打开「事件管理 → 主动安全」可以切换处理状态。
- 接入已有设备服务时才填写 `WVP_ORIGIN`。该设置会替代本机设备服务，不会迁移设备。已有外部媒体服务可填写 `VLSTREAM_ZLM_BASE_URL` 和 `VLSTREAM_ZLM_SECRET`。仅使用可信站点。只在本机监听的服务无法直接接收其他电脑或硬件主动推送，现场接入要配置相应网络、摄像机、协议网关、厂商 SDK、MQTT 或 CameraRTC。安装包不附带这些外部资源。
- 在线 AI 需配置 `CMS_PLATFORM_APP_ID` 和 `CMS_PLATFORM_SECRET_KEY`、登录 OortCloud 并获得可用模型授权。收费算力需要单独的平台授权。未接入设备、录像或事件源时没有现场数据。
- 关闭应用后备份整个 `Instance` 目录。卸载请使用 Windows「已安装的应用」中的 VLStream CMS。卸载保留本机数据，重新安装后继续使用原账号密码。请勿删除数据库或手动重置密钥来解决登录问题。
- 如遇启动失败，先检查磁盘和内存，再通过「打开日志目录」查看相关服务状态。问题反馈请先去掉个人信息与凭据。

此 EXE 未签名，Windows 可能显示未知发布者。安装前可在下载目录运行以下 PowerShell 命令，核对输出与同名校验文件。测试环境为 Windows 10 x64，尚未在独立的 Windows 11 电脑上验收。

```powershell
Get-FileHash .\VLStream-CMS-Desktop-0.1.1-win-x64.exe -Algorithm SHA256
```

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
