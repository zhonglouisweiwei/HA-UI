# 全屋智控界面备份

这份快照来自正在使用的「全屋智控」仪表盘，共 20 个视图。归档包含原始布局、仪表盘设置、7 个前端资源、左侧 HACS 快捷入口，以及 Xiaomi Miot 的橙色图标。

## 下载和解密

- 归档文件 `home-night-2026-12-04.zip.gpg`
- SHA-256 `1abce3a90242fc128c473bfa487afe6c210985945fbf4bfba6c77e848c8de0a6`
- 需要导出时单独保存的恢复密钥。GitHub 上只存储加密归档。

安装 GnuPG 后，在归档所在目录运行下面的命令，并在提示时输入恢复密钥。

```sh
gpg --output home-night.zip --decrypt home-night-2026-12-04.zip.gpg
```

解压得到 `dashboard/`、`www/`、`sidebar/`、`custom_components/` 和 `manifest.json`。清单列出了每个文件的 SHA-256。

## 恢复仪表盘

1. 把归档中 `www/community/` 的资源放到 HA 的 `/config/www/community/` 对应目录。若已有较新的同名资源，先保留现有副本。
2. 在「设置 → 仪表盘 → 资源」按 `dashboard/resources.json` 添加缺少的资源，类型设为 JavaScript 模块。资源菜单需要启用用户资料中的高级模式。若 HA 使用 YAML 管理资源，将相同 URL 和类型合并到现有资源配置。
3. 在「设置 → 仪表盘」新建或打开 `home-night`，按 `dashboard/dashboard-settings.json` 设置标题、图标和侧栏显示。打开该仪表盘的「编辑仪表盘 → 原始配置编辑器」，粘贴 `dashboard/home-night.yaml` 并保存。
4. 若是在全新 HA 上恢复，先安装相关集成、创建所需脚本和辅助元素，再按 `dashboard/entity-references.json` 核对实体 ID。这个归档是界面备份，设备配对、集成凭据、历史数据和自动化定义应从 HA 完整备份恢复。

## 恢复侧栏和图标

1. 将 `www/ha50-marketplace-shortcut.js` 放入 `/config/www/`，再把 `sidebar/panel_custom.yaml` 合并到 `configuration.yaml`。已有 `panel_custom:` 时只追加其中的列表项。侧栏 HACS 入口会打开内置 Marketplace 的「已安装」页面，适用于 HA Core 2026.11 及之后。
2. Xiaomi Miot 已安装时，将归档中的两个图标文件复制到 `/config/custom_components/xiaomi_miot/brand/` 相应位置。集成升级可能替换本地自定义图标。
3. 检查配置并重启 HA Core，再刷新网页。

恢复流程参考 [HA 仪表盘文档](https://www.home-assistant.io/dashboards/dashboards/) 和 [自定义面板文档](https://www.home-assistant.io/integrations/panel_custom/)。
