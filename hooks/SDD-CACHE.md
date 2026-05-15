# sdd-cache 钩子

[`source-driven-development`](../skills/source-driven-development/SKILL.md) 的跨会话引用缓存。跳过冗余的 `WebFetch` 调用，同时不削弱技能"对照当前文档验证"的保证。

## 为什么需要

`source-driven-development` 为每个框架特定的决策获取官方文档。跨会话处理同一项目意味着反复获取相同的页面。将内容缓存为本地内存会与技能矛盾——文档会变化，而过时的缓存会掩盖这一点。

此钩子将获取的内容缓存在磁盘上，但在每次重用时通过 HTTP `If-None-Match` / `If-Modified-Since` **向源服务器重新验证**。仅当服务器响应 `304 Not Modified` 时才从缓存提供内容，这是一次新的验证——而非内存读取。

## 设置

1. 将钩子添加到 `.claude/settings.json`（或 `.claude/settings.local.json` 用于个人使用）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "WebFetch",
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PROJECT_DIR}/hooks/sdd-cache-pre.sh",
            "timeout": 10
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "WebFetch",
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PROJECT_DIR}/hooks/sdd-cache-post.sh",
            "async": true,
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

   `${CLAUDE_PROJECT_DIR}` 解析为你启动 Claude Code 的目录。上面的代码片段适用于钩子位于同一项目内的情况。如果你将 `agent-skills` 安装在其他位置（例如作为 `~/agent-skills` 下的共享插件），请将 `${CLAUDE_PROJECT_DIR}/hooks/...` 替换为每个脚本的绝对路径。

2. 确保 `.claude/sdd-cache/` 在你的 `.gitignore` 中（本仓库已包含）。

3. 像往常一样使用 `/source-driven-development`（或该技能）。无需更改技能或代理的工作流——缓存是透明的。

## 心智模型

以 URL 为键的 HTTP 资源缓存。新鲜度通过 `ETag` / `Last-Modified` 委托给源服务器；没有 TTL，键中不包含提示。

存储的正文不是原始 HTML——`WebFetch` 使用调用者的提示通过模型对每个响应进行后处理，因此我们缓存的是一个代理对页面的解读。键仅保留 URL，以便跨会话重用读取；原始提示作为元数据保留并在命中消息中显示，以便下一个代理判断之前的解读是否适用。

## 工作原理

每个 URL 一个缓存条目，以 JSON 格式存储在 `.claude/sdd-cache/<sha>.json` 中：

| 事件 | 操作 |
|---|---|
| `PreToolUse WebFetch` | 如果条目存在，发送带有 `If-None-Match` / `If-Modified-Since` 的 `HEAD` 请求。在 `304` 时，阻止获取并通过 stderr 将缓存内容返回给代理，原始提示作为元数据展示。否则允许获取。 |
| `PostToolUse WebFetch` | 捕获响应，发出 `HEAD` 请求以记录当前的 `ETag` / `Last-Modified`，并存储 `{url, prompt, etag, last_modified, content, fetched_at}`。 |

**新鲜度规则：**

- 条目仅在源服务器确认 `304 Not Modified` 时才被提供。
- 没有 `ETag` 或 `Last-Modified` 头的条目永远不会被缓存——没有验证器，钩子无法在稍后验证新鲜度，缓存意味着信任内存。
- 缓存键是 `sha256(url)`。同一 URL 使用不同提示会命中同一条目；缓存的正文反映第一次获取时使用的提示，该提示与命中结果一起显示，以便代理决定是重用还是手动重新获取。

**代理看到的内容：**

- 缓存命中：`WebFetch` 通过退出码 2 被阻止。Claude Code 将钩子的 stderr 载荷作为工具错误返回给代理——这是缓存命中的预期信号，而非失败。载荷以 `[sdd-cache] Cache hit for <url>` 为前缀，并将缓存的正文包裹在 `----- BEGIN CACHED CONTENT -----` / `----- END CACHED CONTENT -----` 标记之间，以便代理可以像 `WebFetch` 刚刚返回它一样使用。
- 缓存未命中或过期：`WebFetch` 正常运行；结果被存储以备下次使用。

技能本身未改变。它继续遵循 `DETECT → FETCH → IMPLEMENT → CITE`。钩子仅改变了 `FETCH` 运行时底层发生的事情。

## 本地测试

### 1. 直接对脚本进行冒烟测试

```bash
# 模拟 PostToolUse 载荷：缓存一个页面
echo '{
  "tool_input": {
    "url": "https://react.dev/reference/react/useActionState",
    "prompt": "extract the signature"
  },
  "tool_response": "useActionState(action, initialState) returns [state, formAction, isPending]"
}' | bash hooks/sdd-cache-post.sh

# 检查存储的条目
ls .claude/sdd-cache/
cat .claude/sdd-cache/*.json | jq .

# 模拟同一 URL + 提示的下一次 PreToolUse
echo '{
  "tool_input": {
    "url": "https://react.dev/reference/react/useActionState",
    "prompt": "extract the signature"
  }
}' | bash hooks/sdd-cache-pre.sh
echo "exit=$?"
```

预期结果：

- 第一条命令在 `.claude/sdd-cache/` 下创建一个文件（仅当服务器返回了 `ETag` 或 `Last-Modified` 时）。
- 第二条命令在源服务器回复 `304` 时以退出码 `2` 退出并在 stderr 上输出缓存内容，否则以退出码 `0` 静默退出。

### 2. 在真实会话中端到端测试

1. 按上述方式在 `.claude/settings.local.json` 中注册钩子。
2. 在此仓库中启动 Claude Code 会话。
3. 要求代理获取一个文档页面（例如"获取 `https://react.dev/reference/react/useActionState` 并总结"）。
4. 验证 `.claude/sdd-cache/` 下出现了文件。
5. 要求代理使用相同提示再次获取同一页面。
6. 验证第二次 `WebFetch` 被阻止并返回了缓存内容（在会话记录中可见为带有 `[sdd-cache]` 前缀的工具错误）。

### 3. 新鲜度验证

要确认缓存在文档变更时失效，强制一个 `ETag` 不匹配。选择一个特定条目——当缓存持有多个文件时 `*.json` 是不安全的：

```bash
# 选择你要损坏的条目（替换为实际文件名）
ENTRY=.claude/sdd-cache/e49c9f378670cfbb1d7d871b6dee16d9.json

# 将其 ETag 修改为源服务器不会识别的值
jq '.etag = "W/\"stale-etag-forced\""' "$ENTRY" > "$ENTRY.tmp" && mv "$ENTRY.tmp" "$ENTRY"

# 下一次 PreToolUse 应该未命中（服务器返回 200，而非 304）
echo '{"tool_input":{"url":"...", "prompt":"..."}}' | bash hooks/sdd-cache-pre.sh
echo "exit=$?"   # 预期 0（获取被允许通过）
```

### 4. 调试

两个钩子在调试模式开启时都会将带时间戳的事件写入 `.claude/sdd-cache/.debug.log`。通过以下任一方式启用：

```bash
# 方式 A：环境变量（每次会话）
SDD_CACHE_DEBUG=1 claude

# 方式 B：标记文件（持久）
mkdir -p .claude/sdd-cache && touch .claude/sdd-cache/.debug
# …禁用：rm .claude/sdd-cache/.debug
```

日志捕获 URL、检测到的 `tool_response` 形状、HEAD 状态以及每次调用命中或未命中的原因。当缓存未命中看起来不符合预期时很有用（通常是：源服务器停止发送验证器）。

## 已知限制

- **正文是提示定制的。** 命中返回的是之前代理对页面的解读，原始提示被展示以便当前代理判断是否适用。如果不适用，删除 `.claude/sdd-cache/` 下的文件以强制重新获取。
- **每次缓存写入需要一次额外的 HEAD 请求。** Claude Code 不会暴露 `WebFetch` 已接收的响应头，因此 post 钩子重新查询源服务器以捕获 `ETag` / `Last-Modified`。每次未命中多一次往返——这是保持纯钩子实现而不修改核心的代价。
- **没有 `ETag` 或 `Last-Modified` 的服务器永远不会被缓存。** 大多数官方文档站点（react.dev、docs.djangoproject.com、developer.mozilla.org）会发送验证器。不发送的站点总是重新获取。
- **行为异常的服务器可能返回错误的 `304`。** 这是需要诊断的服务器 bug，而非缓存需要防御的不变量；我们不会用 TTL 来掩盖它。如果发现过期条目，请删除它。
- **缓存是本地的且按项目的。** 没有团队范围的共享缓存。添加一个需要签名的内容可寻址存储层，这超出了范围。

## 依赖要求

- `jq`
- `curl`
- `shasum` 或 `sha256sum`（自动检测）
- Bash 3.2+
