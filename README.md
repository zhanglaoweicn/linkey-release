# LinKey 发布通道

LinKey 是基于 [DeepTutor](https://github.com/HKUDS/DeepTutor)（Apache-2.0）内核的社区桌面发行版。本仓库仅用于承载 LinKey 的安装包与自动更新清单。

## 下载

在 [Releases](https://github.com/zhanglaoweicn/linkey-release/releases/latest) 页面下载 `LinKey_x.y.z_x64-setup.exe`，双击安装即可。

- 系统要求：Windows 10 1809 (x64) 及以上，无需安装 Python / Node.js 等任何环境
- 安装版覆盖升级自动保留并迁移用户数据；便携版更新请下载 zip 后将旧目录 `data\` 拷入新目录

## 自动更新

应用内置更新通道：启动后自动检查 `latest.json`，发现新版本时经镜像加速（GitHub 直连优先，失败回退 gh-proxy.com 等）下载，并做 minisign 签名校验，通过后静默安装并重启。

## 安全

安装包以 minisign 签名（公钥内置于应用）。请勿从第三方渠道获取未签名的安装包。
