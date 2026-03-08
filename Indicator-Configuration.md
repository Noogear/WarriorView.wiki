# indicator/*.yml — 指示器配置

每个 YAML 文件中的顶层键为 **tag 名称**，事件映射脚本通过 tag 引用对应的指示器配置。匹配不到时回退到 `default`。

## 全部可用字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `text-format` | String | `<white>{damage}` | MiniMessage 模板，`{damage}` 替换为格式化后的数值 |
| `decimal-places` | int | `1` | 数值保留的小数位数 |
| `position` | Enum | `AIM` | 生成位置算法（见下方枚举表） |
| `animation` | String | null | 关联的动画定义名称（引用 [[animations/*.yml|Animation-Configuration]]） |
| `billboard` | Enum | `CENTER` | TextDisplay 朝向约束 |
| `see-through` | boolean | `false` | 是否穿透方块渲染 |
| `text-shadow` | boolean | `true` | 是否显示文字阴影 |
| `background` | int | `0x40000000` | ARGB 背景颜色（`0xAARRGGBB` 或十进制） |
| `view-range` | float | `1.0` | 客户端可见距离倍率 |
| `teleport-duration` | int | `0` | 位置/旋转插值 tick 数（0 = 立即传送） |
| `brightness` | int | `-1` | 亮度覆盖（-1 = 使用世界光照） |
| `shadow-radius` | float | `0` | 地面阴影半径 |
| `shadow-strength` | float | `1.0` | 地面阴影强度 |
| `glow-color` | int | `0` | 发光颜色覆盖（RGB，0 = 默认白色） |
| `line-width` | int | `200` | 文本最大行宽（像素） |
| `only-player` | boolean | `true` | 仅在攻击者为玩家时触发 |
| `number-format` | String | null | 数字量化缩写规则名称（引用 [[number-format.yml|Number-Format]]） |
| `char-replace` | String | null | 字符替换规则名称（引用 [[char-replace.yml|Character-Replace]]） |

## position 枚举值

| 值 | 算法 | 适用场景 |
|----|------|----------|
| `AIM` | 点积视线投影 | 近战、有向技能：指示器沿攻击者视线投影到被攻击者近侧表面。对投掷物也适用（投掷物实体位置即撞击点，投影结果自然落在入射面外侧）。 |
| `SURFACE` | AABB 钳制 | 群伤、爆炸、DoT 跳伤：指示器出现在被攻击者身体表面离攻击者最近的点。无方向计算，速度最快；攻击者为 null 时自动退化为在被攻击者自身体内显示。 |
| `IMPACT` | Liang-Barsky 射线检测 | 近战精确命中、投掷物撞击：找出攻击者视线与被攻击者 AABB 的精确入射交点。**硬性 5 格距离限制**——超过 5 格或射线未命中时退回 `(vX, vY + vH × 0.75, vZ)`（上半身中心）。**不适合远程弓箭/狙击**。 |
| `ORIGIN` | 直接取攻击者(眼睛)坐标 | 治愈数字、自 buff、反伤（荆棘）、连击浮字：指示器出现在伤害来源方，而非被攻击者身上。 |

## billboard 枚举值

| 值 | 说明 |
|----|------|
| `FIXED` | 固定在世界空间 |
| `VERTICAL` | 仅竖直旋转 |
| `HORIZONTAL` | 仅水平旋转 |
| `CENTER` | 总是面向玩家 |

## 示例

```yaml
default:
  text-format: "<white>{damage}"
  decimal-places: 1
  position: AIM
  animation: critical_hit
  billboard: CENTER
  see-through: false
  text-shadow: true
  background: 0x40000000
  view-range: 32.0
  only-player: true
  number-format: compact        # 引用 number-format.yml 中的规则
  char-replace: double-struck   # 引用 char-replace.yml 中的规则
```

### 多 tag 示例

```yaml
# damage-indicator.yml
default:
  text-format: "<white>{damage}"
  animation: float_fade

CRITICAL:
  text-format: "<red><bold>✦ {damage} ✦"
  animation: critical_hit

FIRE:
  text-format: "<gold>🔥 {damage}"
  animation: float_fade

POISON:
  text-format: "<dark_green>☠ {damage}"
  animation: float_fade
```
