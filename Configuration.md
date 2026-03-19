# config.yml — 全局配置

插件全局配置文件。修改后执行 `/warriorview reload all` 即可生效。

## 完整配置

```yaml
# ── 调度器（RapidTransientScheduler）──────────────────────────────────────────
# 高性能无锁任务调度器参数。通常无需修改。
scheduler:
  # 时间轮大小（必须为 2 的幂次方，如 32 / 64 / 128）
  # 决定任务延迟精度和调度桶数量
  wheel-size: 64

  # 对象池容量（必须为 2 的幂次方）
  # 更大的池可减少 GC 压力，但占用更多内存
  pool-capacity: 1024

  # 每 tick 最大执行任务数（限流）
  # 防止瞬间大量任务阻塞服务器主线程
  max-tasks-per-tick: 500

  # 连续空闲多少 tick 后调度器进入休眠
  # 30 秒 = 600 ticks
  idle-threshold: 600

# ── 插件集成 ──────────────────────────────────────────────────────────────────
integrations:
  # PlaceholderAPI 集成（需要安装 PlaceholderAPI 插件）
  # 仅在加载/重载时解析占位符，运行期无开销
  placeholderapi:
    enabled: true

  # LuckPerms 集成（需要安装 LuckPerms 插件）
  # 启用后指示器支持按权限节点显示不同样式（variants）
  luckperms:
    enabled: true

# ── 调试 ──────────────────────────────────────────────────────────────────────
# 是否在控制台输出每次重载的耗时日志
timing-log: true
```

## 字段说明

### scheduler — 调度器

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `wheel-size` | int | `64` | 时间轮大小（必须为 2 的幂次方） |
| `pool-capacity` | int | `1024` | 对象池容量（必须为 2 的幂次方），更大的池可减少 GC 压力 |
| `max-tasks-per-tick` | int | `500` | 每 tick 最大执行任务数，防止大量任务阻塞主线程 |
| `idle-threshold` | int | `600` | 连续空闲多少 tick 后调度器进入休眠（600 tick ≈ 30 秒） |

### integrations — 插件集成

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|-----------|
| `integrations.placeholderapi.enabled` | boolean | `true` | 是否启用 PlaceholderAPI 集成，详见 [集成说明](Integrations) |
| `integrations.luckperms.enabled` | boolean | `true` | 是否启用 LuckPerms 集成，详见 [集成说明](Integrations) |

### 调试

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `timing-log` | boolean | `true` | 是否在控制台输出每次重载的耗时日志 |
