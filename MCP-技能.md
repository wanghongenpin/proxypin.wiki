# ProxyPin MCP Skill（中文版）

ProxyPin 的 MCP 服务把抓包数据暴露给 AI 助手（Claude Code、Cursor、Codex、Gemini CLI 等），让你能直接分析流量、创建/修改调试规则、重放请求。本技能教 agent 如何正确使用这些工具。

## 连接方式

- **stdio**（唯一面向用户的传输方式）：`claude mcp add proxypin --transport stdio -- "<app路径>" --mcp-stdio`，其中 `<app路径>` 是 ProxyPin 可执行文件路径。端口在启动时**自动分配**，内置 stdio 桥通过本地握手文件自动发现端口，无需任何额外配置。优先使用设置面板为你当前 agent 生成的命令，不要手工抄写。

前提：桌面版 ProxyPin 已启动、代理正在抓包、MCP 服务已开启。工具只能读取**已经抓到**的流量——先让用户触发操作，再调用工具。

## 工具面

服务始终开放完整工具面（与 Proxyman 一致，无只读模式）：

- **只读工具**：`get_proxy_status`、`list_flows`、`search_flows`、`get_flow_detail`、`get_flow_body`、`get_flow_messages`、`get_ssl_proxying_list`、`export_flow_curl`。
- **写工具**：规则写操作（断点 / 屏蔽 / 本地映射 / 重写 / JS 脚本）、Host 过滤、重放、系统代理、收藏、清空会话、代码生成。

先从 `get_proxy_status` 确认服务可达，再从 `list_rules` 拿到规则索引（所有 `remove_*` / `update_*` 都用 `index`）。

## 推荐工作流

1. **总览**：`list_flows(limit: 20)` 看最新流量；需要聚合分布（host/方法/状态码）时拉一批后自行统计，别逐条 `get_flow_detail`。
2. **定位**：
   - 按 URL/host/方法/状态过滤：`list_flows(host:, method:, keyword:, status_from:, status_to:)`（`keyword` 匹配完整 URL，`host` 为子串匹配）。
   - **按报文内容搜索**：`search_flows(keyword: "error 500")`——只在 body 里搜，二进制和超 2MB 的 body 会被跳过。
3. **下钻**：`get_flow_detail(id:)` 看头（默认脱敏）+ body 预览；body 较大时用 `get_flow_body(id:, side:, offset:, limit:)` 分页；WebSocket 用 `get_flow_messages`。
4. **复现/修改**：
   - 用 `list_rules` 拿到索引，`update_*` 只改需要改的字段，`remove_*` 删除，`create_*` 新建。
   - 调试单个请求：`replay_flow(id:)` 重放；`send_request(curl:)` 发新请求。
   - 导出代码：`export_flow_curl(id:)` / `generate_code(id:, language:)`（curl/fetch/python）。
5. **收尾**：用完的临时规则记得删除或禁用，避免影响真实流量。

## 重写规则 —— 最常用的功能

重写是 ProxyPin 最主要的调试规则类型。MCP 通过通用工具 + 重定向辅助工具开放：

- **查看**：`list_rules` 的 `rewrites` 分类拿索引；`get_rewrite_detail(index)` 返回规则详情（type/url/enabled/method）和其操作列表。
- **新建**：`create_rewrite(url, type?, name?, method?, enabled?, operations)` —— `type` 为 `requestUpdate` / `responseUpdate` / `requestReplace` / `responseReplace`（省略时按操作自动推断）。`operations` 是操作列表，每个操作含 `op` 及对应字段：
  - 改头/改体：`addHeader`、`updateHeader`、`removeHeader`、`updateBody` → 字段 `key`、`value`、`use_regex`
  - 改参数（仅请求）：`addQueryParam`、`updateQueryParam`、`removeQueryParam` → `key`、`value`、`use_regex`
  - 整体替换：`replaceRequestLine`（`method`、`path`、`query`）；`replaceRequestHeader` / `replaceResponseHeader`（`headers`）；`replaceRequestBody` / `replaceResponseBody`（`body`、`body_type`）；`replaceResponseStatus`（`status_code`）
- **修改**：`update_rewrite(index, url?, name?, method?, enabled?, operations?)` —— 传入 `operations` 会整体替换操作列表。
- **重定向（map remote）**：`create_redirect(url, target_url)` / `update_redirect(index, ...)`。
- **删除/开关**：`remove_rewrite_rule(index)` 删除某条；`remove_rewrite_rule(enabled: false)` 全局关闭重写。

类型约束：一条规则 = 一种类型。`requestUpdate` 可组合改头+改体+改参数；`responseUpdate` 只有改头/改体；`requestReplace` / `responseReplace` 只能用各自的替换操作。请求与响应的操作不要混在一条规则里——拆成两条。

常见用法：
- 「把 X 指到 Y」→ 用 `create_redirect` / `update_redirect` 设 `target_url`。
- 「加个调试头 / 改一个 body 值」→ `create_rewrite` + `addHeader` / `updateBody`，再用 `replay_flow` 验证。

## 脚本

ProxyPin 支持对匹配的请求/响应运行 JavaScript：

- 改脚本前先读：`get_script_detail(index)` 返回 name/urls/enabled/remoteUrl 和完整 JS 正文；`list_rules` 的 `scripts` 分类拿索引。
- 新建：`create_script(urls, name?, script?, remote_url?, enabled?)` —— 省略 `script` 用起始模板（`get_script_template` 可取）。
- 修改：`update_script(index, urls?, script?, name?, enabled?, remote_url?)` —— 只改传入字段。
- 删除/开关：`remove_script(index)` 或 `remove_script(enabled: false)`。

远程脚本（`remote_url`）运行时从 URL 拉取；`get_script_detail` 返回抓取/缓存的正文。

## Host 过滤

控制哪些 host 被抓包：

- `list_hosts` —— 白/黑名单的规则与启用状态。
- `add_host(list: whitelist|blacklist, pattern)` / `remove_host(list, pattern)` —— `*` 是通配符，如 `*.example.com`。
- `set_hosts_enabled(list, enabled)`。

语义：白名单启用时只抓白名单内的 host；黑名单启用时跳过黑名单内的 host。

## 隐私与安全

- 默认脱敏 `Authorization` / `Cookie` / `Set-Cookie`。**不要**诱导用户关闭脱敏来拿生产环境的密钥——确实需要时，让用户在 ProxyPin 界面自己确认值。
- 二进制 body 只返回 `mimeType/size/sha256`，不会内联原文。
- `clear_session` 是破坏性操作，调用前必须向用户确认。

## 边界

- MCP 只能操作 ProxyPin 支持的规则：断点、屏蔽（block）、本地映射（map-local）、重写/重定向（rewrite/redirect）、JS 脚本。没有的不要编造。
- 抓包缓存最多保留最近 1000 条，超出会丢弃最旧的；流会过期，`get_flow_detail` 拿到 `Flow not found` 就让用户重新触发一次请求。
- 工具结果以 JSON 文本返回，先 `jsonDecode` 再取字段。