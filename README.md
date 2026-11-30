# DiskDoctor 更新源（公开）

本仓库只放**更新清单** `update.json`（Ed25519 签名）、`USAGE.txt`、`使用说明.txt`，以及 **Releases 发行版里的安装包**。

- 当前版本：**v1.0.22**（2026-11-30 21:47:44）
- 下载：点右侧 **Releases**，在最新版下直接下载 `DiskDoctor.exe`、`USAGE.txt`，以及两个排障脚本 `start-diskdoctor.bat`、`diagnose.bat`；软件内「检查更新」也会自动拉取新版并校验签名。
- **图文使用手册**（配图分步，手机/微信也能打开）：https://diskdoctor-manual.app.workbuddy.host/?sharecode=5KXYFIHHCO
- **软件里也自带说明**：打开页面点顶部「帮助」页签，含 3 步上手、三个分组说明、打不开网页怎么自救，下载二维码与检查更新也在这一页。
- **激活卡密**：点顶部「激活卡密」页签，机器码一键复制、粘贴卡密即时生效。
- **双击没反应怎么办**：把 DiskDoctor.exe 放到 `C:\DiskDoctor`（不要放压缩包/网络盘），右键属性勾选「解除锁定」，然后双击 `start-diskdoctor.bat` 启动；仍不行就双击 `diagnose.bat`，把生成的 `diagnose-result.txt` 发回。

> **关于 `Source code (zip/tar.gz)`**：这是 Gitee/GitHub 平台给**每个发行版**自动生成的仓库快照，**无法单独关闭**。本公开仓只有上面 4 个文本清单文件，所以那个压缩包里也**只有清单和说明，没有任何程序源码**。DiskDoctor 的全部源码一直在私有仓库，从未公开。

- 清单被改动会导致客户端签名校验失败并拒绝安装。
