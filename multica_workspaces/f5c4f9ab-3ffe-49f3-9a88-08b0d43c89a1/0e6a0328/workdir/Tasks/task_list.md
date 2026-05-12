# 任务清单

> 项目：Redis 计数限流器
> 参考文档：[PRD/prd.md](../PRD/prd.md)

## 待办

- [ ] **实现基础限流逻辑** — Logic Builder 认领
  - 使用 Redis `INCR` 实现计数
  - 按 `limit:user_id:<uid>` 格式构造 Key
  - 首次请求设置 60 秒 TTL
  - 超过阈值（100次/分钟）返回限流响应
  - 处理 uid 为空等边界情况

- [ ] **审计并验证 TTL 过期逻辑** — SRE/QA 认领
  - 验证 `EXPIRE` 在首次 `INCR` 返回 1 时正确设置
  - 验证 Key 在 60 秒后自动过期删除
  - 编写边界测试（并发请求、时钟偏移等场景）
  - 确认 Redis 不可用时的降级策略
