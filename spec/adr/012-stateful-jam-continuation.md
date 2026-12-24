# ADR-012：同一网关会话复用同一 Capy jam（有状态续聊）

- 状态：已采纳（2026-12-25，Lux12138 fork）
- 背景：magpie-capy 0.3.2 每个聊天请求都 `POST /app/orgs/:orgId/jams` 新建一个 jam；Capy 桌面端 0.13.3 在已有线程里继续提问走的是 `events.message`：`POST /app/orgs/:orgId/jams/:jamId/message`（payload：`text`、`mentions?`、`files?`、`delivery:"queue"|"steer"`、`model?`、`clientKey?`、`editOf?` 等）。每个请求新建线程既浪费又会堆积大量窗口，且丢失服务端线程上下文。
- 决策：
  1. `CapyAppPort` 新增 `sendJamMessage(jwt, orgId, jamId, SendJamMessageInput, signal?)`；`CapyAppClient` 实现为官方 `/message` 端点，发增量 `text`、`delivery:"queue"`、`model:{modelId,reasoningMode?}`、独立 UUID `clientKey`（幂等键）。
  2. `ChatUseCase` 在实例内维护有界（256 条）+ 24h TTL 的 `threadBindings`（key=`accountKey:orgId:x-magpie-session`）。同一 key 后续请求若 `messages.length >` 上次记录长度，只提取新增的 user/tool 文本作为增量发给同一 `jamId`，然后继续用 `publicApi.streamThread` 读本轮 SSE；首轮仍 `createJam`。无 `sessionKey` 时保持旧行为（每请求新建）。
  3. 网关入口从 `x-magpie-session` 请求头取会话键（与 CatPaw 插件同一约定）；`x-session-id` 存在的下游客户端由网关映射到该头。
  4. 续聊调用返回 404/not_found/model_not_found 时丢弃绑定并回到新建；流未正常完成时删除被复用的绑定；正常 done 后才记录/更新绑定。
- 后果：同一会话在 Capy 侧只有一个 jam 窗口，上下文由服务端线程维护；请求体从“全量扁平 prompt”缩为增量文本；worker 重启后绑定表清空（后续可扩展持久化）。
