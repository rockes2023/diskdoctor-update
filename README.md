# DiskDoctor 发行与更新

本仓库只放更新清单 `update.json`（Ed25519 签名）、`USAGE.txt`，以及 **Releases / 发行版** 里的安装包。

- 当前版本：**v1.0.12**（2026-11-30 10:34:53）
- 下载：请到右侧 **Releases** 页面取 `DiskDoctor.exe`、`USAGE.txt`（使用说明），以及两个排障脚本 `start-diskdoctor.bat`、`diagnose.bat`；仓库里的 raw 文件超过 1MB 时 Gitee 会要求登录，不能直接下载。
- **双击没反应怎么办**：把 DiskDoctor.exe 放到 `C:\DiskDoctor`（不要放压缩包/网络盘），右键属性勾选「解除锁定」，然后双击 `start-diskdoctor.bat` 启动；仍不行就双击 `diagnose.bat`，把生成的 `diagnose-result.txt` 发回。
- 发行版页面上的 `Source code (zip/tar.gz)` 是 Gitee/GitHub **自动生成的仓库快照**，本仓库不含任何程序源码，快照里只有 `update.json`、`README.md`、`USAGE.txt`。程序源码一直存放在私有仓库，不会公开。
- 清单被改动会导致客户端签名校验失败并拒绝安装。
