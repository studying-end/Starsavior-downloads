# StarSavior 公开下载镜像

> 仅发布编译产物，**不含源码**；源码仓库私有。
> GitHub 在国内访问速度不稳定，优先使用官网/OSS 主链接；本仓库作为镜像和备用下载。

## 主程序 v6.5.6

- 完整安装包（首次安装，含 config/profiles/templates）：
  https://github.com/studying-end/Starsavior-downloads/releases/download/v6.5.6/StarSavior_v6.5.6_cloud_20261205.zip
  - 大小：153,227,701 字节
  - SHA-256：`b3ddcba7d04b29b5dc71075aab54868567bf4854705ba6ddc88837c9967a8e83`
- 自动更新整包（已安装用户用，不含用户配置/数据）：
  https://github.com/studying-end/Starsavior-downloads/releases/download/v6.5.6/starsavior-app-6.5.6.zip
  - 大小：139,998,836 字节
  - SHA-256：`5b5d0d3800de5160f920db4a66dcb2506de1487a0e9fd8bd7bd24d035f266017`
- 自动更新 manifest（签名，默认源）：
  https://studying-end.github.io/Starsavior-downloads/app/manifest.json
- OSS 镜像（完整包，国内回退）：
  https://starsavior.oss-cn-guangzhou.aliyuncs.com/download/StarSavior_v6.5.6_cloud_20261205.zip

## 后台输入 helper（实验，默认关闭）

- 文件：`bg_input_bridge.exe`
- 版本：helper v1.1.0（app 6.5.6+ / game 2.80.2809001）
- 大小：70,718,699 字节（约 67.4 MB）
- SHA-256：`de9a2c7566e118e2105a8550044dd47e8a742367d70441f1a4474df3fbbfa59a`
- 下载地址：
  https://github.com/studying-end/Starsavior-downloads/releases/download/helper-v1.1.0/bg_input_bridge.exe
- 校验文件：
  https://github.com/studying-end/Starsavior-downloads/releases/download/helper-v1.1.0/bg_input_bridge.exe.sha256

用法：退出游戏和控制台，把 `bg_input_bridge.exe` 覆盖到 `StarSaviorConsole.exe` 同目录；重新启动游戏后在设置里打开「后台输入（实验）」。

v1.1.0 新增：训练页五行失败率/增益/潜质点读取、训练页 `BUTTON_BACK` 返回修复、只读网络包耐力/潜质点读取。旧版 helper 不会自动升级，必须手动覆盖并重启游戏。

> 风险：Frida 产物可能被杀软误报；后台注入可能违反游戏 ToS，使用风险自负。默认关闭，桥失效自动回退前台输入。

## 数据更新

数据包仍走 OSS（约 13 MB），不放在本仓库：

- manifest：https://starsavior.oss-cn-guangzhou.aliyuncs.com/data/manifest.json
- 当前数据版本：2026.12.04.2
