# MCP 集成

ProxyPin 内置 MCP（Model Context Protocol）服务，把抓包数据暴露给 AI 编程助手（Claude Code、Codex、Cursor、Gemini CLI、Kimi、MarsCode 等），让 AI 直接分析流量、创建/修改调试规则、重放请求。

ProxyPin 作为 MCP **服务端**，有两种形态：

| 形态 | App 运行位置 | 传输方式 | 绑定 / 鉴权 | 注册名 |
|---|---|---|---|---|
| **桌面端** | 你的电脑（macOS/Windows/Linux） | **Streamable HTTP**（客户端不会拉起 App） | 仅绑定 `127.0.0.1:9127`，无 token（本机即信任边界） | `proxypin_desktop` |
| **手机 / 局域网** | 你的手机（iOS/Android） | **Wi-Fi Streamable HTTP** | 绑定 `0.0.0.0`，必须带 Bearer **token** | `proxypin_mobile` |

两个条目并存、互不覆盖，因此同一个 AI 客户端可以同时连着电脑抓包和手机抓包。

## 架构

**桌面端（HTTP，单进程）：**

```
AI 助手 (Claude/Cursor/Codex…)
    │  Streamable HTTP  →  http://127.0.0.1:9127/mcp
    ▼
ProxyPin 桌面 App（你自己启动的那个）
    │
    ▼
抓包索引 / 调试规则管理器
```

- 客户端通过本机回环 HTTP 直连正在运行的 App，**不再有桥进程**——启动 AI 客户端不会唤起 ProxyPin，也不会闪 Dock 图标。
- 桌面固定监听 **9127** 端口；若该端口被占用，则回退到系统随机端口，以面板显示的 URL 为准。

**手机 / 局域网（HTTP）：**

```
电脑上的 AI 助手                              手机上的 ProxyPin
(Claude/Cursor/Codex…)        ── 同一 Wi-Fi ──> 0.0.0.0:<端口>/mcp
    Streamable HTTP + Authorization: Bearer <token>     抓包索引 / 规则管理器
```

- 手机绑定所有网卡并对外提供 `/mcp`，每个请求都必须携带 App 中显示的 Bearer token。
- 电脑端通过一键脚本（或粘贴配置）把手机注册为远程 MCP server。
- MCP 控制的是**正在运行、抓到该流量的那个 ProxyPin 实例**，不是云端 API。

## 桌面端接入

1. 打开桌面版 ProxyPin → 顶部工具栏 AI 图标 → MCP 服务面板。
2. 打开「启用 MCP」开关，等待状态变为「运行中」。
3. 选择对应客户端，用「一键配置」自动执行，或复制命令到终端运行。

| 客户端 | 类型 | 接入命令 |
|---|---|---|
| Claude Code | CLI | `claude mcp add proxypin_desktop -s user --transport http "http://127.0.0.1:9127/mcp"` |
| Codex (OpenAI) | CLI | `codex mcp add proxypin_desktop --transport http "http://127.0.0.1:9127/mcp"` |
| Gemini CLI | CLI | 见面板生成的 `.gemini/settings.json` 配置 |
| Kimi (Moonshot) | CLI | `kimi mcp add --transport http proxypin_desktop "http://127.0.0.1:9127/mcp"` |
| Cursor | IDE | 面板生成 `.cursor/mcp.json`，粘贴到 `mcpServers` |
| GitHub Copilot | IDE | 面板生成 `settings.json` 片段，粘贴到 `mcp.servers` |
| MarsCode / 通义灵码 / Cherry Studio | IDE | 面板生成的 HTTP/URL 配置 |

若 9127 端口被占用，App 会改用随机端口；请直接复制面板里的实际 URL，不要手抄。

> 注册一律使用**用户级**（`-s user`），在任意项目目录都生效。请保持桌面 App 运行、代理在抓包；添加后**重启助手**（Claude Code / Cursor）才会加载。

## 手机 / 局域网接入

1. 手机上：打开 ProxyPin → 设置 → MCP 服务，开启开关并开始抓包。
2. 确保手机和电脑连接**同一个 Wi-Fi**。
3. 在手机页面复制服务地址（`http://<手机IP>:<端口>/mcp`）和 token。
4. 在电脑上按系统运行对应的一键命令，脚本会自动探测已安装的客户端（Claude Code、Codex、Cursor、Gemini CLI）并完成配置：

**macOS / Linux（终端）：**

```sh
curl -s -H "Authorization: Bearer <token>" http://<手机IP>:<端口>/mcp/setup.sh | sh
```

**Windows（PowerShell）：**

```powershell
irm -Headers @{ Authorization = "Bearer <token>" } http://<手机IP>:<端口>/mcp/setup.ps1 | iex
```

命令里的 IP/端口/token 都已在手机页面填好，直接复制即可——端口每次启动都会重新分配。脚本会先把原有配置备份为 `*.bak`，重复执行安全（幂等）。

**其他客户端**（Cline、Cherry Studio、VS Code Copilot 等）：手机页面还提供通用 `mcpServers` JSON 片段，粘贴到客户端的 MCP 设置即可：

```json
{
  "mcpServers": {
    "proxypin_mobile": {
      "type": "http",
      "url": "http://<手机IP>:<端口>/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

完成后重启 AI 客户端。

## 示例提示词

接入后可以这样指挥 AI（两端同时连着时，可指明「电脑抓包」或「手机抓包」）：

- **分析单条请求**：「分析抓包里 ID 是 xxx 的请求，告诉我这个接口在做什么、有没有异常」
- **分析历史会话**：「列出我保存的抓包历史，帮我分析今天上午那份里的请求」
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

给下列任意工具传 `history_id`（来自 `list_histories`）即可读取**保存的历史会话**，而不是实时缓冲；不传则查实时抓包。

| 工具 | 说明 |
|---|---|
| `get_proxy_status` | 获取抓包状态：是否录制、代理端口、SSL 拦截、MCP 版本、缓冲条数 |
| `list_histories` | 列出已保存的历史会话（id/名称/请求数）；把某个 `id` 作为 `history_id` |
| `list_flows` | 列出抓包摘要（无头无体），最新在前；支持 `history_id/limit/offset/host/method/status_from/status_to/keyword/since_ms` 过滤 |
| `search_flows` | 在请求/响应 **body** 里全文搜索子串（忽略大小写，跳过二进制与超大 body）；支持 `history_id` |
| `get_flow_detail` | 单条详情：头（默认脱敏）+ query + body 预览，分页取剩余用 `get_flow_body`；支持 `history_id` |
| `get_flow_body` | 分页读取某条请求/响应的 body 文本；二进制只返回 `mimeType/size/sha256`；支持 `history_id` |
| `get_flow_messages` | 分页读取某条流的 WebSocket 帧（文本帧含 payload）；历史会话不保存帧（返回 `available:false`） |
| `get_ssl_proxying_list` | 查看 HTTPS 拦截状态与黑/白名单域名 |
| `export_flow_curl` | 把一条抓包导出为可运行的 cURL 命令（默认脱敏敏感头）；支持 `history_id` |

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
| `replay_flow` | 重放一条抓包（走当前代理），返回最新响应；支持 `history_id` |
| `send_request` | 构造并发一个新请求（支持原始 curl 或 method/url/headers/body） |
| `add_favorite` | 把一条抓包存入收藏；支持 `history_id` |
| `clear_session` | 清空实时缓冲里的全部已抓流量（MCP 缓冲 + App 列表），**破坏性**；不会删除已保存的历史会话 |
| `generate_code` | 生成可运行代码：curl / fetch（JS）/ python；支持 `history_id` |

## 隐私与安全

- **脱敏默认开启，且是硬门槛**：「脱敏敏感数据」开启（默认）时，`Authorization` / `Proxy-Authorization` / `Cookie` / `Set-Cookie` 一律替换为 `***redacted***`，客户端无法通过传 `redact: false` 绕过。只有你在 App 中主动关闭脱敏后才会返回原始值。
- **桌面端**只绑定 `127.0.0.1`、无需 token；响应为 JSON 且不带 CORS 头，浏览器页面无法跨站读取。
- **手机/局域网**必须携带 Bearer token，该令牌拥有工具的完整访问权限，请只在可信的同一 Wi-Fi 下使用。点手机上的「重置令牌」可立即作废旧令牌并签发新令牌（随后需重新跑一次配置）。
- 二进制 body 只返回 `mimeType/size/sha256`，不内联原文。
- `clear_session` 会清空抓包列表，是破坏性操作。

## 常见问题

**Q：`proxypin_desktop` 显示连接失败？**
桌面 App 未运行、MCP 开关未开，或注册在别的作用域。在桌面面板重新点一次「一键配置」，然后重启助手。

**Q：`proxypin_mobile` 连接失败？**
检查手机和电脑是否同一 Wi-Fi、手机屏幕亮着且 MCP 在运行、IP/端口/token 是否一致（端口每次重启都会变，需要重跑一键命令）；重置过令牌也会让旧配置失效。

**Q：手机和电脑能同时连着用吗？**
可以。两者分别注册为 `proxypin_mobile` 和 `proxypin_desktop`（独立的工具命名空间），互不覆盖；同时在线时告诉 AI 你要查哪一端即可。

**Q：一键配置提示「already exists」？**
属正常现象，条目会被直接替换/更新。重复执行安全，并会把原配置备份为 `*.bak`。

**Q：AI 能分析以前保存的抓包吗（不只是实时流量）？**
可以。AI 先调 `list_histories`，再给 `list_flows` / `get_flow_detail` / `replay_flow` 等传 `history_id`。`history_id` 是稳定 id（会话文件名时间戳），按需读取、内存只保留一个小型 LRU；被淘汰的会话会自动从磁盘重读。历史不保存 WebSocket 帧，`clear_session` 也不会删除这些历史文件。

**Q：桌面端端口是多少？**
桌面端地址固定为 `http://127.0.0.1:9127/mcp`；若 9127 被占用则回退随机端口，面板会显示实际 URL。手机端的端口会显示在 App 中并已内嵌在一键命令里。

**Q：怎么移除手机端条目？**
Claude Code：`claude mcp remove proxypin_mobile -s user`；Cursor/Gemini：从 `~/.cursor/mcp.json` / `~/.gemini/settings.json` 删除 `proxypin_mobile` 键；Codex：从 `~/.codex/config.toml` 删除 `[mcp_servers.proxypin_mobile]` 段。

## 更多

- MCP 协议：https://modelcontextprotocol.io
- ProxyPin 主页：https://github.com/wanghongenpin/proxypin
