# MCP 集成

ProxyPin 内置 MCP（Model Context Protocol）服务，把抓包数据暴露给 AI 编程助手（Claude Code、Codex、Cursor、Gemini CLI、Kimi、MarsCode 等），让 AI 直接分析流量、创建/修改调试规则、重放请求。

- 传输方式：**stdio**（唯一面向用户的传输），端口在启动时自动分配，无需手动配置
- 服务仅绑定本机 `127.0.0.1`，本机即信任边界
- 桌面端 ProxyPin 需保持运行、代理在抓包、MCP 服务已开启

## 架构

```
AI 助手 (Claude/Cursor/Codex…)
    │  stdio (命令: <app> --mcp-stdio)
    ▼
ProxyPin 内嵌 stdio 桥进程
    │  通过本地握手文件发现端口
    ▼
127.0.0.1 进程内 MCP HTTP 服务（自动分配端口）
    │
    ▼
抓包索引 / 调试规则管理器
```

- 助手通过 stdio 拉起 `ProxyPin --mcp-stdio` 桥进程，桥把 JSON-RPC 转发到进程内 HTTP 服务
- 端口每次启动**自动分配**，桥通过 `~/.proxypin/mcp_handshake.json` 自动发现，无需任何手动配置
- MCP 控制的是**正在运行的本地 ProxyPin**，不是云端 API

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

## 示例提示词

接入后你可以这样指挥 AI：

- **分析单条请求**：「分析抓包里 ID 是 xxx 的请求，告诉我这个接口在做什么、有没有异常」
- **按内容定位**：「在抓包里搜索响应体包含 'error 500' 的请求」
- **排查某个域名**：「列出所有发往 api.example.com 的请求，按状态码统计」
- **加调试头**：「给所有匹配 `*.example.com` 的请求加一个 `X-Debug: 1` 请求头」
- **重写响应体**：「把 api.example.com 响应体里的 `123` 全部替换成 `456`」
- **重定向**：「把 `*.staging.example.com` 的请求全部重定向到 `https://api.example.com`」
- **本地 Mock**：「把 `https://api.example.com/ping` 映射成本地返回 `{"ok":true}` 的假响应」
- **重放验证**：「重放抓到的 ID xxx 请求，把最新响应告诉我」
- **导出**：「把 ID xxx 的请求导出成 curl / Python / fetch 代码」

## 工具面

服务始终开放完整工具集（无只读模式）。下表按能力分组。

### 抓包读取

| 工具 | 说明 |
|---|---|
| `get_proxy_status` | 获取抓包状态：是否录制、代理端口、SSL 拦截、MCP 版本、缓冲条数 |
| `list_flows` | 列出抓包摘要（无头无体），最新在前；支持 `limit/offset/host/method/status_from/status_to/keyword/since_ms` 过滤 |
| `search_flows` | 在请求/响应 **body** 里全文搜索子串（忽略大小写，跳过二进制与超大 body） |
| `get_flow_detail` | 单条详情：头（默认脱敏）+ query + body 预览，分页取剩余用 `get_flow_body` |
| `get_flow_body` | 分页读取某条请求/响应的 body 文本；二进制只返回 `mimeType/size/sha256` |
| `get_flow_messages` | 分页读取某条流的 WebSocket 帧（文本帧含 payload） |
| `get_ssl_proxying_list` | 查看 HTTPS 拦截状态与黑/白名单域名 |
| `export_flow_curl` | 把一条抓包导出为可运行的 cURL 命令（默认脱敏敏感头） |

### 规则管理

| 工具 | 说明 |
|---|---|
| `list_rules` | 列出全部调试规则及索引（断点/屏蔽/映射/重写/脚本），`remove_*`/`update_*` 都用该索引 |
| `create_breakpoint` / `update_breakpoint` / `remove_breakpoint` | 请求/响应断点，`url` 为正则匹配完整 URL |
| `create_block` / `update_block` / `remove_block` | 屏蔽匹配请求/响应，`url` 为通配符 |
| `create_map_local` / `update_map_local` / `remove_map_rule` | 本地映射：把匹配 URL 替换成本地定义的 status/headers/body 假响应 |
| `create_rewrite` / `update_rewrite` / `get_rewrite_detail` | 通用重写：改头、改体、改参数、整体替换（`operations` 逐条描述操作） |
| `create_redirect` / `update_redirect` / `remove_rewrite_rule` | 重定向（map remote）：匹配 `url` 通配符转发到 `target_url` |

### 脚本

| 工具 | 说明 |
|---|---|
| `create_script` / `update_script` / `remove_script` | JS 脚本规则，可修改请求/响应；支持 `name/urls/script/remote_url/enabled` |
| `get_script_detail` | 读取某条脚本的完整信息（name/urls/enabled/remoteUrl + 脚本正文），改前先读 |
| `get_script_template` | 获取内置脚本模板（onRequest/onResponse 骨架） |

### Host 过滤

| 工具 | 说明 |
|---|---|
| `list_hosts` | 查看白/黑名单的规则与启用状态 |
| `add_host` / `remove_host` | 增删 host 规则，`*` 为通配符（如 `*.example.com`） |
| `set_hosts_enabled` | 启用/停用某个名单（白名单启用时只抓名单内；黑名单启用时跳过名单内） |

### 抓包 / 环境

| 工具 | 说明 |
|---|---|
| `toggle_recording` | 启动/停止录制（停用时会还原系统代理并停止抓包） |
| `enable_ssl_proxying` | 全局开启 HTTPS 拦截（需先信任 CA，见 `get_certificate_status`） |
| `set_system_proxy` | 开关系统 HTTP/HTTPS 代理（仅桌面） |
| `get_certificate_status` | 查询根 CA 是否已安装/信任（桌面） |

### 调试 / 产出

| 工具 | 说明 |
|---|---|
| `replay_flow` | 重放一条抓包（走当前代理），返回最新响应 |
| `send_request` | 构造并发一个新请求（支持原始 curl 或 method/url/headers/body） |
| `add_favorite` | 把一条抓包存入收藏 |
| `clear_session` | 清空全部已抓流量（MCP 缓冲 + App 列表），**破坏性** |
| `generate_code` | 生成可运行代码：curl / fetch（JS）/ python |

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
- AI Agent 技能：<https://github.com/wanghongenpin/proxypin/wiki/MCP-%E6%8A%80%E8%83%BD>（教 agent 如何正确使用 MCP 工具）