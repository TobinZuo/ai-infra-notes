# 拆解 MCP Events（SEP-3415）：常驻 Agent 怎样从轮询走向事件驱动

- **Date**: 2026-12
- **Category**: Protocol / Agent Runtime
- **Source Basis**: Official MCP `ext-events` Beta specification & `schema.ts` (**公开规范静态解读，非实测**)
- **Full Article**: [X Article (@Tobin2027)](https://x.com/Tobin2027/status/2136878659743211684)

## Summary

MCP Events（SEP-3415）为常驻 Agent 引入标准化的事件订阅与投递机制，解决传统 Tool Call 模式下必须高频轮询（“轮询税”）的问题。

### 核心拆解维度

1. **事件契约（Event Contract）**：围绕 `ext-events` Beta 规范与 `schema.ts` 定义统一事件载荷、订阅生命周期与游标标识。
2. **三模投递架构（Poll / Push / Webhook）**：
   - `Upstream → MCP Server → Poll / Push / Webhook → Client SDK 事件循环 → Agent Runtime`
   - 适配短连接、长连接流式推送以及异步服务端回调等不同部署形态。
3. **Cursor 断连恢复机制**：通过游标恢复断连期间的增量事件流，并区分三种投递模式下的恢复语义与异常信号。
4. **两层安全模型与明确非保证边界**：
   - 拆分**协议规范覆盖层**与 **Agent Runtime 自担边界**（包括 SSRF 防护、Webhook 验签与不可信载荷隔离）。
   - 明确标出规范**不保证全局严格有序与天然幂等**之处，要求下游 Runtime 自行处理去重与乱序。
