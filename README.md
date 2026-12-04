# StarSavior 公开下载镜像

> 仅发布编译产物，**不含源码**；源码仓库私有。
> GitHub 在国内访问速度不稳定，优先使用官网/OSS 主链接；本仓库作为镜像和备用下载。

## 主程序 v6.5.5

- 完整安装包（首次安装，含 config/profiles/templates）：
  https://github.com/studying-end/Starsavior-downloads/releases/download/v6.5.5/StarSavior_v6.5.5_cloud_20261204.zip
  - 大小：153,227,701 字节
  - SHA-256：`2139663c1b090a3aba625c3cf6bed5d3b56fa598c197e5ba7485434495f2d952`
- 自动更新整包（已安装用户用，不含用户配置/数据）：
  https://github.com/studying-end/Starsavior-downloads/releases/download/v6.5.5/starsavior-app-6.5.5.zip
  - 大小：139,998,836 字节
  - SHA-256：`523383f19d0db0074bef9f8e1e93c3eaec5eff427ae38433c09d30be31a491ea`
- 自动更新 manifest（签名，默认源）：
  https://studying-end.github.io/Starsavior-downloads/app/manifest.json
- OSS 镜像（完整包，默认官网/国内主链接）：
  https://starsavior.oss-cn-guangzhou.aliyuncs.com/download/StarSavior_v6.5.5_cloud_20261204.zip

## 后台输入 helper（实验，默认关闭）

- 文件：`bg_input_bridge.exe`
- 版本：helper v1.0.0（app 6.5.5 / game 2.80.2809001）
- 大小：70,712,841 字节（约 67.4 MB）
- SHA-256：`0e9f3835a357a0c9d22c58c656283973203700a2019e80396b1ba9110dbe7f91`
- 下载地址：
  https://github.com/studying-end/Starsavior-downloads/releases/download/helper-v1.0.0/bg_input_bridge.exe
- 校验文件：
  https://github.com/studying-end/Starsavior-downloads/releases/download/helper-v1.0.0/bg_input_bridge.exe.sha256

用法：把 `bg_input_bridge.exe` 放到 `StarSaviorConsole.exe` 同目录，在设置里打开「后台输入（实验）」。

> 风险：Frida 产物可能被杀软误报；后台注入可能违反游戏 ToS，使用风险自负。默认关闭，桥失效自动回退前台输入。

## 数据更新

数据包仍走 OSS（约 13 MB），不放在本仓库：

- manifest：https://starsavior.oss-cn-guangzhou.aliyuncs.com/data/manifest.json
- 当前数据版本：2026.12.04.2
