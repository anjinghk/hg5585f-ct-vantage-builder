# HG5585F CT Vantage Builder

这是一个独立的 GitHub Actions 云编译项目。工作流会在运行时拉取 `pbs05/ponwrt` 源码，只叠加以下定制：

- 集成并默认启用 `luci-theme-vantage`。
- 首次启动设置时区为 `Asia/Shanghai` / `CST-8`。

其余配置沿用 PonWrt 的 `configs/an7581.config` 和 `configs/release.config`。编译产物只收集标准版 `fiberhome_hg5585f-ct` 镜像，不包含 `usb-sfp` 变体。

## 手动运行

1. 打开仓库的 **Actions**。
2. 选择 **Build HG5585F CT Vantage**。
3. 点击 **Run workflow**。
4. `upstream_ref` 默认是 `master`，也可以填上游分支或 tag。
5. 编译结束后，在运行页面的 **Artifacts** 下载 `hg5585f-ct-vantage-firmware`。

## 刷写

- 升级已有 OpenWrt/PonWrt：使用 `*-sysupgrade.itb`。
- 恢复或临时启动：使用 `*-initramfs-recovery.itb`。
- 跨固件或不确定旧配置兼容性时，不保留旧配置。
- Factory、U-Boot、光校准数据备份和恢复由操作者自行负责。
