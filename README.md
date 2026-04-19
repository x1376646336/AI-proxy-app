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



因此当前代理的 `responses` 模式做了专门适配：

- 如果 Claude Code 发的是流式请求，代理直接转发上游 SSE，再映射成 Anthropic SSE
- 如果 Claude Code 发的是非流式请求，代理也会对上游强制使用 SSE，然后在代理内部聚合成最终 JSON 再返回
- 如果 Claude Code 带着很长的 `tool_result`、历史消息或大 `max_tokens` 继续请求，代理会先压缩工具结果和历史输入，再转发给 `flux-code.cc`
- 如果上游仍然返回 `invalid_value`，代理会自动再做一次更激进的压缩重试


## Electron 桌面端

现在项目支持一个 Electron 应用端，包含：

- 主窗口：直接打开当前代理控制台
- 自动接管：如果本地代理没启动，Electron 会尝试自动拉起 `src/server.mjs`
- CLI 监控：自动扫描系统里的常见 AI CLI 进程，任务结束时弹出桌面通知提醒
