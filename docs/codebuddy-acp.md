# 用 WorkBuddy 的 CodeBuddy 做答疑 Agent

把 WorkBuddy 桌面版的智能体内核 CodeBuddy Code 作为 aicat 的 ACP Agent 接入，
用于课程答疑。CodeBuddy 的模型比 Codex/Claude 便宜，且已随 WorkBuddy 安装。

## 前置

- 已安装 CodeBuddy CLI（`codebuddy`，本机已装 2.191.3）。
- 已用 WorkBuddy 账号登录一次（终端 `CODEBUDDY_INTERNET_ENVIRONMENT=internal codebuddy`
  里执行 `/login`，选 Login with WeChat）。
- 握手已验证：`protocolVersion=1`、`loadSession=true`、`mcpCapabilities.http=true`，
  满足 aicat 对 ACP Agent 的全部要求（多轮会话 + Room 回复所需的 HTTP MCP）。

## 包装脚本

aicat 的 `messageExecution.acpAgents` 只能配 `command` / `args`，不能传环境变量，
所以用 `scripts/codebuddy-acp` 注入 `CODEBUDDY_INTERNET_ENVIRONMENT=internal` 再启动。

## 权限处理

CodeBuddy 的权限请求只要被 aicat 拒绝一次（例如模型想跑 Bash 查时间），
整个回合就以 `cancelled` 结束，回复发不出去。为此做了两层处理：

1. **aicat 识别 CodeBuddy 的权限请求格式**（`internal/agent/acp.go` 的
   `acpPermissionOutcome`）。CodeBuddy 把工具名放在
   `toolCall._meta["codebuddy.ai/toolName"]`：直接调用时是
   `mcp__aicat__messages_send`；开启工具延迟加载时是 `DeferExecuteTool`，
   真实工具名在 `toolCall.rawInput.toolName`。只放行 `mcp__aicat__` 开头的工具。
2. **包装脚本限制 CodeBuddy 的工具**，让模型不去请求会被拒的工具：
   - `--tools "Read,Glob,Grep"`：内置工具只留只读，答疑够用；
   - `--permission-mode dontAsk`：未预先放行的调用直接判拒，不发权限请求，模型继续回答；
   - `--allowedTools "mcp__aicat__messages_send mcp__aicat__rooms_list"`；
   - `CODEBUDDY_DEFER_TOOL_LOADING=false`：MCP 工具按真名调用，放行规则才对得上。

这也挡住了学员借聊天诱导 Agent 执行命令、写文件或读答疑目录以外的文件。

## 人设和知识库（本机配置，不进仓库）

企业微信扩展会写入自己的渠道默认 prompt，盖过 `roomDefaults.prompt`，所以答疑人设
不放在 Room prompt 里，而是由包装脚本追加到 CodeBuddy 的系统提示。新建
`~/.aicat/codebuddy-acp.conf`（sh 语法）：

```sh
CODEBUDDY_ACP_PROMPT_FILE=/path/to/persona.md          # 追加到系统提示
CODEBUDDY_ACP_ADD_DIRS="/path/to/kb:/path/to/courseware"  # 允许 Read/Grep 的目录，冒号分隔
```

改完不用重启 aicat；结束正在运行的 `codebuddy --acp` 进程，下一条消息就会按新配置启动。

## aicat.yaml 配置

在 aicat 配置目录的 `aicat.yaml` 里加：

```yaml
messageExecution:
  acpAgents:
    codebuddy:
      command: /Users/<你>/ws/git/aicat/scripts/codebuddy-acp
```

然后把答疑 Room 的 Agent 设为 `codebuddy`。模型用 Room 的 `model` 字段选
（例如 `deepseek-v4.1-flash`、`hy4flash`、`glm-5.4` 等 CodeBuddy 支持的 id）。
答疑的系统提示词和课件目录放进 Room 的 instructions / 工作区即可，
桌面版里的「专家」和办公插件命令行用不到，不影响纯问答。

## 验证（不碰企业微信）

```sh
echo '{"jsonrpc":"2.0","id":0,"method":"initialize","params":{"protocolVersion":1,"clientCapabilities":{},"clientInfo":{"name":"aicat","version":"1"}}}' \
  | scripts/codebuddy-acp
```

返回 `"protocolVersion":1` 且 `agentCapabilities.loadSession=true` 即通。
