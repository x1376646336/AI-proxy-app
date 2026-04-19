# AI-proxy-app
AI 本地代理器 打包版

# Claude Code -> FluxCode Proxy

# 界面介绍
## 首页
<img width="2706" height="1712" alt="image" src="https://github.com/user-attachments/assets/ef86c01e-6f53-4a36-a299-4e8bb8a2436e" />
## 线路管理
<img width="2706" height="1712" alt="image" src="https://github.com/user-attachments/assets/e5381ca4-96b9-4bb8-8b88-013ad4cb0b44" />
## AI聊天
<img width="2706" height="1712" alt="image" src="https://github.com/user-attachments/assets/a66a4867-0c64-414d-bdd8-ebb6f69dbaab" />
## 诊断中心
<img width="2706" height="1712" alt="image" src="https://github.com/user-attachments/assets/430d5ae4-a65f-4916-b525-c67f9509791d" />





一个给 `Claude Code` 用的 Anthropic 兼容代理。

`Claude Code` 继续按 Anthropic `/v1/messages` 协议发请求，代理内部把请求转给 `flux-code.cc` 的 `responses` 上游。

## 当前状态

- 已验证文本对话可用
- 已验证 Anthropic 流式事件可用
- 已验证 `tool_use` / `tool_result` 主循环可用
- 已适配 `flux-code.cc` 的真实行为：非流式 `responses` 响应体经常没有最终文本，文本实际在 SSE 事件里
- 已针对 Claude Code 读文件场景做兼容：超大 `tool_result` 会在代理侧先压缩，避免上游直接报 `invalid_value`

关键点：

- Claude Code 侧保留 Claude 风格模型名
- 代理侧用 `OPENAI_MODEL` 指定真实上游模型
- 不要把 `gpt-*` 直接填到 Claude Code 的 `ANTHROPIC_MODEL`
- 对 `flux-code.cc`，`OPENAI_API_MODE` 必须用 `responses`

## FluxCode 特性

`flux-code.cc` 和标准 OpenAI 兼容网关有两个关键差异：

- `POST /responses` 可用，但非流式 JSON 响应里可能没有最终文本
- `GET /responses/{id}` 不可用
- `POST /chat/completions` 不可用

因此当前代理的 `responses` 模式做了专门适配：

- 如果 Claude Code 发的是流式请求，代理直接转发上游 SSE，再映射成 Anthropic SSE
- 如果 Claude Code 发的是非流式请求，代理也会对上游强制使用 SSE，然后在代理内部聚合成最终 JSON 再返回
- 如果 Claude Code 带着很长的 `tool_result`、历史消息或大 `max_tokens` 继续请求，代理会先压缩工具结果和历史输入，再转发给 `flux-code.cc`
- 如果上游仍然返回 `invalid_value`，代理会自动再做一次更激进的压缩重试

这也是当前版本能正常兼容 `flux-code.cc` 的核心。

## 启动

先准备环境变量：

```bash
export OPENAI_API_KEY="sk-..."
export OPENAI_BASE_URL="https://flux-code.cc"
export OPENAI_MODEL="gpt-5.4"
export PROXY_API_KEY="proxy-secret"
export OPENAI_API_MODE="responses"
export DEBUG_UPSTREAM="1"
```

启动：

```bash
npm start
```

默认监听：

```text
http://127.0.0.1:3100
```

## Electron 桌面端

现在项目支持一个 Electron 应用端，包含：

- 主窗口：直接打开当前代理控制台
- 自动接管：如果本地代理没启动，Electron 会尝试自动拉起 `src/server.mjs`
- CLI 监控：自动扫描系统里的常见 AI CLI 进程，任务结束时弹出桌面通知提醒

安装依赖：

```bash
npm install
```

如果你本机全局 `npm` 源是 `npmmirror`，而安装 Electron 时出现 `ETIMEDOUT`、`Electron failed to install correctly` 或缺少 `node_modules/electron/path.txt`，当前项目已经内置了项目级 `.npmrc`：

- 包元数据优先走 `https://registry.npmjs.org/`
- Electron 二进制优先走 `https://npmmirror.com/mirrors/electron/`
- 同时提高了超时和重试窗口，避免大包下载过早失败

如果之前已经装坏过一次，先重新拉取 Electron：

```bash
rm -rf node_modules/electron
npm install
```

如果只想补装 Electron 二进制，也可以直接执行：

```bash
node node_modules/electron/install.js
```

验证是否安装完整：

```bash
test -f node_modules/electron/path.txt && cat node_modules/electron/path.txt
```

启动桌面端：

```bash
npm run desktop
```

打包说明：

- `npm run build:mac` 生成的 `.app` 不再内置当前工作目录里的真实上游密钥
- 发布包内只保留线路名称、Base URL、模型和路由参数，`openAIAPIKey`/`openAIProject` 会被清空，来源默认禁用
- 发布包内的 `proxy-stats.json` 也会重置为空白模板，避免把本机请求历史一起带出去
- 本地开发态 `npm start` / `npm run desktop` 仍然继续读取你当前根目录下的 `proxy-config.json`

说明：

- 桌面端默认仍然连接 `http://127.0.0.1:3100`
- 当前桌面端只保留主窗口，不再创建悬浮小窗
- 关闭主窗口时会直接退出桌面端，并结束它拉起的代理子进程
- 默认监控的 CLI 关键词为 `claude, claude-code, codex, gemini, aider, qwen`
- 如果你想自定义监控范围，可以在启动前设置 `DESKTOP_CLI_WATCH_PATTERNS`

例如：

```bash
DESKTOP_CLI_WATCH_PATTERNS="claude,codex,gemini" npm run desktop
```

健康检查：

```bash
curl http://127.0.0.1:3100/health
```

如果你已经通过页面或接口保存过配置，代理会优先读取根目录下的 `proxy-config.json`。

## Codex / FluxCode 配置参考

如果你本机 Codex 直接连 `flux-code.cc`，配置大致如下：

```toml
model_provider = "fluxcode"
model = "gpt-5.4"
model_reasoning_effort = "high"

[model_providers.fluxcode]
name = "fluxcode"
base_url = "https://flux-code.cc"
wire_api = "responses"
requires_openai_auth = true
```

这个代理就是按这条 `responses` 线路来适配的。

## Claude Code 配置

把下面内容写进 `~/.claude/settings.json` 的 `env`：

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "proxy-secret",
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:3100",
    "ANTHROPIC_MODEL": "claude-sonnet-4-5",
    "ANTHROPIC_REASONING_MODEL": "claude-sonnet-4-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-4-5",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-sonnet-4-5",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "claude-sonnet-4-5",
    "ENABLE_TOOL_SEARCH": "true"
  }
}
```

说明：

- `Claude Code` 发给代理的是 `ANTHROPIC_AUTH_TOKEN`
- 代理校验的是 `PROXY_API_KEY`
- Claude Code 看到的模型名应该是 Claude 风格，比如 `claude-sonnet-4-5`
- 代理真正发给上游的模型名由 `OPENAI_MODEL` 控制，比如 `gpt-5.4`
- 代理返回给 Claude Code 的仍然是 Claude Code 请求时使用的模型名

## 多来源切换与自动负载均衡

现在代理支持维护多个上游来源，适合把不同站点、不同模型线路统一挂在同一个本地代理后面，并按健康状态自动分流。

配置结构已经升级为：

- 全局代理设置：`PROXY_API_KEY`、日志开关、重试参数、输出上限等
- 全局路由设置：`routingMode`
- 来源列表：每个来源单独保存 `name`、`OPENAI_BASE_URL`、`OPENAI_API_KEY`、`OPENAI_PROJECT`、`OPENAI_MODEL`、`OPENAI_API_MODE`、`balanceModels`、`enabled`、`baseWeight`、`maxConcurrency`、`priority`
- 当前生效来源：`activeSourceId`

页面上的配置区已经支持：

- 新建来源
- 编辑任意来源
- 删除来源
- 一键切换当前生效来源
- 切换手动 / 自动路由
- 为每个来源设置“参与负载均衡的请求模型”，例如 `claude-sonnet-4-5, claude-opus-4-1`
- 在页面查看 `routePreview`、来源健康分、并发占用、最近延迟、冷却状态、实际命中来源

接口上也提供了对应动作：

```bash
curl http://127.0.0.1:3100/api/config
curl http://127.0.0.1:3100/api/config -H "content-type: application/json" -d '{"debugUpstream":true}'
curl http://127.0.0.1:3100/api/config -H "content-type: application/json" -d '{"routingMode":"auto"}'
curl http://127.0.0.1:3100/api/config/source -H "content-type: application/json" -d '{"sourceName":"backup","openAIBaseURL":"https://example.com","openAIAPIKey":"sk-...","openAIModel":"gpt-5.4","openAIAPIMode":"responses","balanceModels":"claude-sonnet-4-5,claude-opus-4-1","enabled":true,"baseWeight":120,"maxConcurrency":6,"priority":2}'
curl http://127.0.0.1:3100/api/config/switch -H "content-type: application/json" -d '{"sourceId":"backup-xxxxxx"}'
curl http://127.0.0.1:3100/api/config/source/delete -H "content-type: application/json" -d '{"sourceId":"backup-xxxxxx"}'
```

自动模式选择规则：

- 只从 `enabled=true` 且配置完整的来源里选
- 如果来源配置了 `balanceModels`，只参与这些请求模型的自动分流
- 每次按 `baseWeight * healthScore * capacityFactor * priorityBoost` 计算有效权重
- 成功会逐步恢复健康分
- 失败会降权，连续失败进入冷却
- `401/403/无效令牌` 会被重罚，避免继续命中坏来源
- `Please run /login`、`DAILY_LIMIT_EXCEEDED`、`billing_error`、额度耗尽这类失效会被识别成长期降级来源，并在页面标注“需要登录”或“额度耗尽”

兼容性说明：

- 旧版单来源 `proxy-config.json` 会在启动时自动迁移成多来源结构
- 旧的 `POST /api/config` 如果继续带 `openAI*` 字段，仍会写回当前活动来源，不会直接失效

## 直接测试

非流式：

```bash
curl http://127.0.0.1:3100/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: proxy-secret" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-sonnet-4-5",
    "max_tokens": 256,
    "messages": [
      {
        "role": "user",
        "content": "say hello"
      }
    ]
  }'
```

流式：

```bash
curl http://127.0.0.1:3100/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: proxy-secret" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-sonnet-4-5",
    "max_tokens": 256,
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "say hello"
      }
    ]
  }'
```

工具调用第一段：

```bash
curl http://127.0.0.1:3100/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: proxy-secret" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-sonnet-4-5",
    "max_tokens": 128,
    "tools": [
      {
        "name": "get_weather",
        "description": "Get the weather",
        "input_schema": {
          "type": "object",
          "properties": {
            "city": { "type": "string" }
          },
          "required": ["city"]
        }
      }
    ],
    "tool_choice": { "type": "any" },
    "messages": [
      {
        "role": "user",
        "content": "what is the weather in shanghai? use the tool"
      }
    ]
  }'
```

## 页面和排障

首页控制台：

```text
http://127.0.0.1:3100/
```

常用接口：

```bash
curl http://127.0.0.1:3100/health
curl http://127.0.0.1:3100/api/stats
curl 'http://127.0.0.1:3100/api/logs?limit=80'
curl http://127.0.0.1:3100/api/config
curl http://127.0.0.1:3100/api/claude-config
```

注意：

- `zsh` 下带 `?` 的 URL 需要加引号
- `DEBUG_UPSTREAM=1` 会打印请求摘要和 SSE 事件摘要
- 当前日志已经对超长 `instructions` 做截断，不会再把整段系统提示刷出来
- 当前日志会记录请求压缩信息，例如 `[proxy] request compacted aggressive=0 ...`
- 首页配置区现在会额外读取 `~/.claude/settings.json`，直接显示 Claude Code 当前使用的 `ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN` 和模型配置，并检查它是否真的指向本代理
- 现在日志区会追加请求级监控摘要，例如 `[request] SUCCESS ...`、`[request] ERROR ...`、`[admin] claude config requested`
- 日志面板支持“全部日志 / 关键日志”切换，默认展示“全部日志”，可以避免过滤后看起来“没日志更新”
- 首页自动路由区会显示 `requestedModel`、`routePreview`、每个来源的 `balanceModels`
- 最近请求列表会显示实际命中的 `routeSourceName` 和 `latencyMs`

如果 Claude Code 仍然报错，优先检查：

1. `curl http://127.0.0.1:3100/health` 是否返回 `configured: true`
2. `ANTHROPIC_AUTH_TOKEN` 是否等于代理的 `PROXY_API_KEY`
3. `ANTHROPIC_BASE_URL` 是否指向 `http://127.0.0.1:3100`
4. `ANTHROPIC_MODEL` 是否仍是 Claude 风格模型名，而不是 `gpt-*`
5. `curl http://127.0.0.1:3100/api/stats` 里的最近失败请求是什么
6. 如果失败发生在 Claude Code 读文件之后，先看 `/api/logs` 里是否出现 `[proxy] request compacted ...`，以及最近请求的 `input` 是否已经恢复为正常值而不是 `0`

## 已知限制

- `count_tokens` 目前是近似估算，不是模型官方 tokenizer
- 只覆盖 Claude Code 主通路需要的常见字段，没有完整实现全部 Anthropic API
- 图像、多模态、prompt caching、container/tool beta 字段暂未支持
- `flux-code.cc` 的 `responses` 返回结构如果以后变化，SSE 聚合规则可能还要继续对齐
