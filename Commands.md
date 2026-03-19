# 命令

## 权限节点

| 权限 | 说明 | 默认 |
|------|------|------|
| `warriorview.admin` | 所有命令权限（子权限的父节点） | OP |
| `warriorview.reload` | 执行 /wv reload 系列命令 | OP |
| `warriorview.list` | 执行 /wv list 系列命令 | OP |
| `warriorview.info` | 执行 /wv info 命令 | OP |

> 拥有 `warriorview.admin` 即自动拥有上述所有子权限。

## 命令列表

### reload（需要 `warriorview.reload`）

| 命令 | 说明 |
|------|------|
| `/warriorview reload` | 智能重载（仅重载有变更的模块） |
| `/warriorview reload all` | 强制重载所有配置 |
| `/warriorview reload animations` | 仅重载动画定义 |
| `/warriorview reload indicators` | 仅重载指示器配置 |
| `/warriorview reload formatters` | 仅重载数字格式和字符替换规则 |
| `/warriorview reload scripts` | 仅重载事件映射脚本 |

### list（需要 `warriorview.list`）

| 命令 | 说明 |
|------|------|
| `/warriorview list` | 显示 list 子命令用法提示 |
| `/warriorview list actions` | 列出已注册的脚本动作 |
| `/warriorview list mappings` | 列出已加载的事件映射脚本 |
| `/warriorview list indicators` | 列出已加载的指示器标签 |
| `/warriorview list animations` | 列出已加载的动画定义 |

### info（需要 `warriorview.info`）

| 命令 | 说明 |
|------|------|
| `/warriorview info` | 显示插件版本及各模块已加载数量概览 |
| `/warriorview` | 同 /warriorview info |

## 别名

- `/wv` — `/warriorview` 的简写
- `/sv` — `/warriorview` 的简写
