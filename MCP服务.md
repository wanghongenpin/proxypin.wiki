# MCP 集成

ProxyPin 内置 MCP（Model Context Protocol）服务，把抓包数据暴露给 AI 编程助手（Claude Code、Codex、Cursor、Gemini CLI、Kimi、MarsCode 等），让 AI 直接分析流量、创建/修改调试规则、重放请求。

- 传输方式：**stdio**（唯一面向用户的传输），端口在启动时自动分配，无需手动配置
- 服务仅绑定本机 `127.0.0.1`，本机即信任边界
- 桌面端 ProxyPin 需保持运行、代理在抓包、MCP 服务已开启

## 启用

1. 打开桌面版 ProxyPin → 设置 → MCP Service
2. 打开「启用 MCP」开关，等待状态变为「运行中」
3. 保持窗口开着，不要退出

## 接入你的 AI 助手

MCP 设置面板里选择对应客户端，复制命令框里的接入命令，在终端运行（或用「一键配置」自动执行）。

| 客户端 | 类型 | 接入命令 |
|---|---|---|
| Claude Code | CLI | `claude mcp add proxypin --transport stdio -- "<app>" --mcp-stdio` |
| Codex (OpenAI) | CLI | `codex mcp add proxypin -- "<app>" --mcp-stdio` |
| Gemini CLI | CLI | 见面板生成的 `.gemini/settings.json` 配置 |
| Kimi (Moonshot) | CLI | `kimi mcp add --transport stdio proxypin -- "<app>" --mcp-stdio` |
| Cursor | IDE | 面板生成 `.cursor/mcp.json`，粘贴到 `mcpServers` |
| GitHub Copilot | IDE | 面板生成 `settings.json` 片段，粘贴到 `mcp.servers` |
| MarsCode / Lingma / Cherry Studio | IDE | 面板生成的 STDIO 配置 |

`<app>` 是 ProxyPin 可执行文件路径，面板会自动填好。

> 找不到 `proxypin`：`claude mcp add` 默认写入**当前目录项目**的配置。请在你实际使用助手的目录运行，或用 `--scope user` 注册到用户级；添加后**重启助手**（Claude Code / Cursor）才会加载。

## 工具面

服务始终开放完整工具集（无只读模式）。

**只读工具**：`get_proxy_status`、`list_flows`、`search_flows`、`get_flow_detail`、`get_flow_body`、`get_flow_messages`、`get_ssl_proxying_list`、`export_flow_curl`

**写工具**：
- 规则：`list_rules`、`create/update/remove_breakpoint`、`create/update/remove_block`、`create/update/remove_map_local`、`create_rewrite` / `update_rewrite` / `get_rewrite_detail`（改头、改体、改参数、整体替换）、`create_redirect` / `update_redirect` / `remove_rewrite_rule`
- 脚本：`create_script`、`update_script`、`get_script_template`、`remove_script`
- 抓包/环境：`toggle_recording`、`enable_ssl_proxying`、`set_system_proxy`、`get_certificate_status`、Host 过滤（`list_hosts` / `add_host` / `remove_host` / `set_hosts_enabled`）
- 调试：`replay_flow`、`send_request`、`add_favorite`、`generate_code`、`clear_session`

推荐工作流：先用 `get_proxy_status` 确认可达，用 `list_flows` 看总览，`search_flows` 按 body 内容定位，`get_flow_detail` 下钻，`list_rules` 拿索引后 `create_*` / `update_*` / `remove_*` 改规则，`replay_flow` 验证。

## 隐私与安全

- 默认开启「脱敏敏感数据」：发给 AI 的 `Authorization` / `Proxy-Authorization` / `Cookie` / `Set-Cookie` 值一律替换为 `***redacted***`，避免生产密钥泄露。需要原始值时在界面自行确认，不建议关闭后交给 AI。
- 二进制 body 只返回 `mimeType/size/sha256`，不内联原文。
- `clear_session` 会清空抓包列表，是破坏性操作。

## 常见问题

**Q: AI 助手列表里看不到 proxypin？**
运行接入命令的目录要与使用助手的目录一致，或 `--scope user`；添加后重启助手。

**Q: 一键配置提示「already exists」？**
表示已经配置过，属正常情况，不会报错。

**Q: 显示连接失败？**
ProxyPin 桌面端未运行，或 MCP 开关未开启。打开后重启助手。

**Q: 端口是多少？**
无需关心。端口每次启动自动分配，stdio 桥通过本地握手文件自动发现。

## 更多

- MCP 协议：https://modelcontextprotocol.io
- ProxyPin 主页：https://github.com/wanghongenpin/proxypin