# WarriorView

高性能 Minecraft 伤害/治愈数字显示插件，基于 Paper 1.21+ 和 PacketEvents。

## 特性

- **伤害/治愈数字可视化** — 实体受到伤害或治愈时在实体旁生成浮动数字
- **高性能事件脚本** — 声明式 YAML 事件映射，条件判断/多分支/数学运算灵活组合
- **高度可定制** — 指示器外观、动画效果、数字格式、字符替换均可独立配置
- **关键帧 + 方程式动画** — 支持语法糖简写的关键帧动画和 gloomlib-math 表达式驱动的方程式动画，可通过模板参数化复用
- **视角坐标空间** — 动画运动可相对于攻击者朝向，实现方向感知的伤害特效
- **GloomLib 脚本引擎** — 声明式 YAML 脚本，条件判断 + 多分支 + 数学运算 + 复合条件
- **Folia 兼容** — 完整的 Folia 调度器支持

## 依赖

| 依赖 | 版本 | 说明 |
|------|------|------|
| **Paper** | 1.21+ | 必须 |
| **PacketEvents** | 2.x | 必须，需在 WarriorView 之前加载 |
| **LuckPerms** | 5.x | 可选，启用后支持按权限节点区分指示器样式 |
| **PlaceholderAPI** | 2.x | 可选，启用后支持在文本/格式配置中使用全局占位符 |
| **Folia** | — | 兼容（非必须） |

## 快速导航

- [Getting Started](Getting-Started) — 安装与配置文件结构
- [Commands](Commands) — 命令列表
- [Integrations](Integrations) — LuckPerms 变体 / PlaceholderAPI 占位符
- **配置文件：**
  - [config.yml](Configuration)
  - [message.yml](Message-Configuration)
  - [number-format.yml](Number-Format)
  - [char-replace.yml](Character-Replace)
  - [indicator/*.yml](Indicator-Configuration)
  - [animations/*.yml](Animation-Configuration)
  - [event-mapping/*.yml](Event-Mapping)
- **脚本引擎：**
  - [脚本引擎完整参考](Script-Engine)
  - [数学表达式](Math-Expressions)
