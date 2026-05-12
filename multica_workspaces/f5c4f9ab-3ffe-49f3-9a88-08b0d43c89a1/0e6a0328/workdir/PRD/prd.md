# Redis 计数限流器 — 设计规范 (PRD)

## 概述

基于 Redis 的原子计数器实现用户级请求限流，防止单一用户滥用接口。

## 核心逻辑

使用 Redis 的 `INCR` 指令进行原子计数。每次用户请求到达时：

1. 构造 Key：`limit:user_id:<uid>`
2. 执行 `INCR <key>`
3. 若返回值为 `1`，说明是该时间窗口内的首次请求，执行 `EXPIRE <key> 60` 设置 60 秒过期
4. 若返回值超过限制阈值，则拒绝请求

## 限制规则

| 项目 | 规则 |
|------|------|
| 限流维度 | 按 `user_id` 独立计数 |
| 时间窗口 | 1 分钟（60 秒）滑动窗口 |
| 限制阈值 | 每个 user_id 每分钟最多 100 次请求 |
| 超限行为 | 返回 HTTP 429 Too Many Requests，并在响应头中携带 `Retry-After` |

## Key 设计规范

- **格式**：`limit:user_id:<uid>`
- **命名空间**：`limit` — 独立前缀，便于 Redis 实例中与其他业务 Key 区分
- **分隔符**：冒号 `:` — 遵循 Redis Key 命名惯例，便于在 Redis GUI 工具中按层级浏览
- **参数**：`<uid>` 替换为实际的 user_id 值

### 示例

| user_id | Redis Key |
|---------|-----------|
| `alice` | `limit:user_id:alice` |
| `user_12345` | `limit:user_id:user_12345` |
| `3f7a9b` | `limit:user_id:3f7a9b` |

## TTL 策略

- 窗口内首次 `INCR` 返回 `1` 时设置 `EXPIRE 60`
- 60 秒后 Key 自动过期删除，计数器重置
- TTL 设置与 `INCR` 之间不做事务保护（允许极小概率的竞态条件，优先保证性能）

## 边界情况

- **uid 为空或非法字符**：直接拒绝，不执行 Redis 操作
- **Redis 不可用**：根据运维策略决定 fail-open（放行）或 fail-closed（拒绝）
