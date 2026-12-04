# 🏎️ GT Racing Cockpit UI

最新实际使用的「全屋智控」界面已单独归档，见 [加密备份和恢复说明](backups/home-night/README.md)。

一款专为 Home Assistant 打造的 **发烧级、全屏高信息密度、赛博竞速风 (Cyberpunk Racing)** 极致响应式仪表盘方案。

<img width="2552" height="1274" alt="image" src="https://github.com/user-attachments/assets/65f12baf-eff0-4b64-a08a-ade5658f6a12" />
<img width="2552" height="1274" alt="image" src="https://github.com/user-attachments/assets/b7466b39-e4ff-47b8-b4a2-192f6c56e575" />
<img width="2552" height="1274" alt="image" src="https://github.com/user-attachments/assets/60251316-2bf4-4f35-bf81-d612c4eb90e9" />


## 🌟 核心设计理念 (Core Philosophy)
常规的 Home Assistant 仪表盘往往充斥着大面积留白和宽大呆板的卡片，在设备较多时需要频繁进行上下或横向滚动，效率极低。

本项目彻底推翻了“卡片堆砌”的传统，以 **“超高信息密度、视觉压迫感、零滚动限制”** 为终极目标：
1. **F1 方向盘级整合**：将长达几十项设备的家庭空间（例如包含十几路开关、空调、地暖、空净、新风、各类传感器的全配主卧）通过极致的空间利用，**百分之百压缩在单一屏幕内**，杜绝任何滚动条。
2. **5列机械开关矩阵**：摒弃流式拉伸，采用物理级锁死的 5 列高精度机械按钮矩阵排列，像真实的飞船操控台一样严丝合缝。
3. **竞速美学渲染**：深度运用斜切边缘 (Skewed Borders/Clip-paths)、赛博霓虹质感发光 (Neon Glows)、深邃的碳纤维拟态暗底，辅以不同房间的竞速色调（法拉利红、剧毒青、赛博蓝等）主题映射。
4. **全向无缝导航**：抛弃 Home Assistant 低效的层级子视图(Sub-Views)加载机制，依靠左侧固定的 `input_select` 侧边栏与条件渲染卡片 (Conditional Cards)，实现房间的瞬间无感切换。

## ⚙️ 架构说明 (Architecture Mechanics)

整个面板使用 Python 脚本生成极度庞大的 YAML 流，而非手动拼凑，确保了高度可扩展性和像素级的 CSS 注入锁定：

- `generate_dashboard.py`: 核心母核生成工厂。修改代码顶部的 `rooms_data` 字典即可自动生成带有复杂 `card_mod` 注入和固定堆叠框架的高级 Lovelace YAML 文件。内置了 V12 终极强压算法解决 HA 原生 Grid 渲染器的鬼畜行距拉伸问题。
- `deploy_ha.py`: 通过 Home Assistant WebSocket API 自动拦截旧配置进行备份，并瞬间热更部署新的 `ha_cyber_ui_x.yaml`，全程无需重启 Home Assistant 或手动粘贴代码。
- `ha_cyber_ui_example.yaml`: 最终生成的完整 YAML 演示，可直接复制此内容放入您的 Dashboard 的“原始配置编辑器”中生效。

## 📦 依赖插件 (Prerequisites)
要完美运行本主题，您需要通过 [HACS](https://hacs.xyz/) 安装以下核心前端模块：
1. **[Mushroom](https://github.com/piitaya/lovelace-mushroom)**: 负责高度定制化和一致性的温控、灯光调光、进度条等控件。
2. **[button-card](https://github.com/custom-cards/button-card)**: 构建竞速风机械开关、斜切导航条与矢量发光图形标题的绝对主力。
3. **[layout-card](https://github.com/thomasloven/lovelace-layout-card)**: 提供底层 `1fr 6.5fr` 无缝左右分栏支撑。
4. **[card-mod](https://github.com/thomasloven/lovelace-card-mod)**: 进行 CSS 层面的暴力改写、高度钳制和霓虹发光渲染。

## 🚀 快速起步 (Getting Started)

1. **环境准备**：
   确保您的环境中已安装 Python 3 和必要的包：
   ```bash
   pip install pyyaml websockets
   ```
2. **编写您的设备拓扑**：
   打开 `generate_dashboard.py`，根据您的实际 Home Assistant 的 `entity_id` 替换 `rooms_data` 字典中的对象：
   ```python
   "书房": {
       "icon": "mdi:laptop",
       "switches": [
           {"id": "switch.desk_lamp", "name": "显示器挂灯"}
       ],
       "sensors": ["sensor.cpu_temp"]
   }
   ```
3. **生成仪表盘**：
   ```bash
   python generate_dashboard.py
   ```
   *控制台将输出生成的 .yaml 文件，包含所有底层强关联。*
4. **验证与部署**：
   打开并配置 `deploy_ha.py`，填入您的 HA 本地/公网地址与长期访问令牌：
   ```python
   HA_URL = "ws://192.168.1.100:8123/api/websocket"
   TOKEN = "ey..."
   ```
   然后执行一键推送：
   ```bash
   python deploy_ha.py
   ```

## 🛠️ 关于 V12 渲染引擎限制
由于 Home Assistant 官方的 Vertical Stack 与 Grid 容器在遇到不规则宽度屏幕时，存在自作主张将元素“等比拉伸至屏幕底端”的强制机制。导致 UI 常出现中间空白巨大的尴尬现象。
本 V12 方案采用**“原生嵌套阵列” (Nested Stack Chunking)** 技术。彻底放弃 Grid 的网格流体力学计算，强行将设备按每 5 个水平切片 (Horizontal Stack)，再拼接入禁止高度扩张的堆叠块中。由此保证了**每一个机械按钮不仅宽度严格受控，上下高度间距也如同悍马钉一样死死嵌入在缝隙不超过 30% 按钮高度的神奇比例中**。

---
**Created by Antigravity AI Engine based on precise User Instructions.**
