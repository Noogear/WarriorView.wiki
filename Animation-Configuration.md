# animations/*.yml — 动画配置

根键为 `animation:`，每个子键为一个动画定义名称，在 [[indicator/*.yml|Indicator-Configuration]] 中通过 `animation` 字段引用。

## 动画类型

| `type` | 说明 |
|--------|------|
| `keyframe` | 关键帧动画（语法糖或原生 NMS 参数） |
| `equation` | 方程式驱动动画（gloomlib-math 表达式） |
| `preset` | 预设引用（复用 `presets/` 中的定义） |

---

## settings 共享字段

所有动画类型均可配置 `settings` 块：

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `billboard` | Enum | `CENTER` | 面向约束 |
| `see-through` | boolean | `false` | 穿透渲染 |
| `text-shadow` | boolean | `false` | 文字阴影 |
| `background` | String | `"transparent"` | ARGB 颜色（`"#AARRGGBB"` 或 `"transparent"`） |
| `view-range` | float | `1.0` | 可见距离倍率 |
| `teleport-duration` | int | `0` | 插值 tick 数 |
| `brightness` | int | `-1` | 亮度覆盖 |
| `shadow-radius` | float | `0` | 阴影半径 |
| `shadow-strength` | float | `1.0` | 阴影强度 |
| `glow-color` | int | `0` | 发光颜色 |
| `line-width` | int | `200` | 行宽（像素） |
| `offset` | Object | `{x:0, y:0, z:0}` | 每实例随机偏移 |

### offset 字段

`x`/`y`/`z` 支持两种写法：
- **数字**：`x: 0.5` — 固定偏移
- **字符串**：`x: "r * 0.6 - 0.3"` — gloomlib-math 表达式（变量 `r` ∈ [0, 1)）

---

## keyframe — 关键帧动画

使用 `timeline` 定义关键帧序列。首帧必须用 `time:`，后续帧用 `duration:`。

### 语法糖字段（简易写法）

| 字段 | 格式 | 说明 |
|------|------|------|
| `move` | `{up, down, right, left, forward, backward}` | 相对位移 |
| `size` | 数字 或 `{width, height}` | 缩放（统一或非均匀） |
| `tilt` | `{left, right}` | Z 轴旋转角度 |
| `spin` | `{left, right}` | Y 轴旋转角度 |
| `opacity` | `"N%"` 或 `0-127` | 文本透明度 |

### 原生 NMS 字段（优先于语法糖）

| 字段 | 格式 | 说明 |
|------|------|------|
| `translation` | `[x, y, z]` | 绝对位置 |
| `scale` | `[x, y, z]` | 缩放向量 |
| `left_rotation` | `[x,y,z,w]` 或 `[ex,ey,ez]` | 左旋转（四元数或欧拉角） |
| `right_rotation` | `[x,y,z,w]` 或 `[ex,ey,ez]` | 右旋转（四元数或欧拉角） |
| `text_opacity` | `0-127` | 文本不透明度 |

### 示例

```yaml
animation:
  critical_hit:
    type: keyframe
    settings:
      billboard: center
      background: "transparent"
      offset:
        x: "r * 0.6 - 0.3"
        y: "r * 0.4"
        z: "r * 0.6 - 0.3"
    timeline:
      - time: 0
        size: 1.0
        opacity: 100%
      - duration: 5
        size: 1.5
        move: { up: 0.15 }
      - duration: 15
        size: 1.0
        move: { up: 0.4 }
      - duration: 15
        move: { up: 0.3 }
        opacity: 0%
```

---

## equation — 方程式动画

使用 gloomlib-math 表达式驱动动画，可实现螺旋、波浪等复杂运动轨迹。

详细的表达式语法参考 → [[数学表达式|Math-Expressions]]

| 字段 | 类型 | 说明 |
|------|------|------|
| `duration` | int/String | 持续 tick 数（支持表达式） |
| `sample_interval` | int | 采样间隔（tick） |
| `math.position` | `{x, y, z}` | 位置表达式（变量 `t`=tick, `r`=random） |
| `math.scale` | `{x, y, z}` | 缩放表达式 |
| `math.rotation` | `{x, y, z}` | 欧拉角旋转表达式（度） |
| `math.opacity` | String | 不透明度表达式（0-127） |

### 示例

```yaml
animation:
  spiral_rise:
    type: equation
    settings: { billboard: center }
    duration: 50
    sample_interval: 2
    math:
      position:
        x: "sin(t * 0.3) * 0.6"
        y: "t * 0.05"
        z: "cos(t * 0.3) * 0.6"
      opacity: "127 - t * 2.5"
```

---

## preset — 预设引用

复用 `presets/` 中已定义的动画，可选覆盖显示设置。

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | String | **必填**，指向已加载的动画/预设名称 |
| `settings` | Object | 可选，覆盖引用动画的显示设置 |

### 示例

```yaml
animation:
  my_anim:
    type: preset
    id: float_fade
```

---

## animations/presets/*.yml — 预设库

根键为 `preset:`，优先于 `animation:` 加载。预设格式与普通动画定义一致，可被 `type: preset` 引用。

```yaml
preset:
  float_fade:
    type: keyframe
    settings: { billboard: center }
    timeline:
      - time: 0
        size: 1.0
        opacity: 100%
      - duration: 30
        move: { up: 0.7 }
        opacity: 0%
```
