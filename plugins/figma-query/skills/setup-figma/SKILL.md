---
name: figma-query-setup-figma
description: "\"Set up figma-query MCP server with SLOP management and configure Figma access token. 配置 figma-query MCP 服務器及 Figma 訪問令牌。 Use when: setting up figma-query for first time, configuring figma access token, installing figma mcp server, troubleshooting figma connection, registering figma-query with slop\""
disable-model-invocation: true
---

# Figma Query Setup

配置 figma-query MCP 服務器供 Claude Code 使用。

## Your Task

按以下步驟設置 figma-query：

### Step 1: Check Prerequisites

**REQUIRED:** 首先確認用戶已配置 Figma 訪問令牌。

令牌應存於密鑰管理器，僅交予 figma-query 一程。勿寫入 `~/.bashrc`、`~/.zshrc`：寫入則每一終端、每一 agent 皆持之。勿請用戶貼令牌於對話。

核查是否已存（僅問有無，不顯其值）：
```bash
bctl secret has FIGMA_ACCESS_TOKEN && echo stored   # BeagleTerm
[ -n "$FIGMA_ACCESS_TOKEN" ] && echo set            # 其他環境
```

若未存，指引用戶自行：

1. 訪問 https://www.figma.com/developers/api#authentication
2. 點擊「Get personal access token」
3. 複製令牌
4. 存之：
   - **BeagleTerm**：Settings > Secrets，名 `FIGMA_ACCESS_TOKEN`，delivery 選 on-request
   - **其他**：任一能以環境變量啟動命令之密鑰管理器（如 1Password 之 `op run`）

### Step 2: Install MCP Server

**優先嘗試 SLOP-MCP：**

調用以下工具檢查 slop-mcp 可用性：
```
mcp__plugin_slop-mcp_slop-mcp__get_metadata
```

若 slop-mcp 可用，以 SLOP 註冊 figma-query。令牌由 `bctl secret run` 於啟動時交予該程（用其他密鑰管理器者，代以其命令）：
```
mcp__plugin_slop-mcp_slop-mcp__manage_mcps
action: register
name: figma-query
type: command
command: bctl
args: ["secret", "run", "FIGMA_ACCESS_TOKEN", "--", "npx", "-y", "@standardbeagle/figma-query@latest"]
scope: user
```

**若 slop-mcp 不可用，直接安裝：**

若 slop-mcp 工具調用失敗（工具未找到），回退至直接 Claude MCP 安裝：
```bash
claude mcp add figma-query -- bctl secret run FIGMA_ACCESS_TOKEN -- npx -y @standardbeagle/figma-query@latest
```

### Step 3: Verify Setup

調用 `info` 測試連接：

**使用 slop-mcp：**
```
mcp__plugin_slop-mcp_slop-mcp__execute_tool
mcp_name: figma-query
tool_name: info
parameters: {topic: "status"}
```

**使用直接安裝：**
```
mcp__plugin_figma-query_figma-query__info
topic: status
```

應返回 figma-query 服務器狀態信息。若失敗，協助用戶排查令牌配置。

## Available Tools

設置完成後，以下 figma-query 工具可用：

| Tool | Purpose |
|------|---------|
| `info` | Progressive discovery help and status |
| `sync_file` | Export file to local cache |
| `get_tree` | View file structure |
| `list_components` | List all components |
| `list_styles` | List all styles |
| `query` | Query nodes with DSL |
| `search` | Full-text search |
| `get_node` | Get node details |
| `get_css` | Extract CSS |
| `get_tokens` | Get token references |
| `wireframe` | Visual structure |
| `export_assets` | Export images/icons |
| `export_tokens` | Export design tokens |
| `download_image` | Download images |
| `diff` | Compare versions |

**訪問模式：**
- SLOP: `mcp__plugin_slop-mcp_slop-mcp__execute_tool` with `mcp_name: figma-query, tool_name: <tool>`
- Direct: `mcp__plugin_figma-query_figma-query__<tool>`

## Troubleshooting

### Token Not Found

核查令牌之有無（勿 `echo` 其值，對話記錄將永存之）：
```bash
bctl secret has FIGMA_ACCESS_TOKEN && echo stored
```

若未存，見 Step 1。

### Server Not Responding

直接測試服務器：
```bash
bctl secret run FIGMA_ACCESS_TOKEN -- npx @standardbeagle/figma-query info
```

若使用 SLOP，檢查服務器狀態：
```
mcp__plugin_slop-mcp_slop-mcp__manage_mcps
action: status
name: figma-query
```

### Tool Not Found Errors

若 figma-query 工具不可用：
1. 確認安裝已成功完成
2. 核查服務器是否已註冊：`claude mcp list` 或用 SLOP 的 `manage_mcps`（`action: list`）
3. 嘗試重連：用 SLOP 的 `manage_mcps`（`action: reconnect, name: figma-query`）
4. 必要時重新安裝

### Rate Limited

- Figma API 有速率限制（查閱文檔了解當前限制）
- 用 `sync_file` 在本地緩存文件
- 用 `from_cache: true` 參數從緩存查詢，避免 API 調用

## Unregistering

從 SLOP 移除 figma-query：

```yaml
mcp__plugin_slop-mcp_slop-mcp__manage_mcps
action: unregister
name: figma-query
```

## Next Steps

設置後：
1. 用 `/figma-sync` 同步 Figma 文件
2. 用 `/adversarial-design-library` 提取完整設計庫
