# AI Roundtable - AI 圆桌讨论

> 四个大模型同台讨论，共享完整上下文，您可以随时插话追问。

## 项目简介

AI 圆桌讨论是一个纯前端的 Web 应用，让多个真实的大语言模型围绕您发起的话题进行深度讨论。不同于角色扮演式的"模拟对话"，这里的每个模型都以自己的方式思考和表达。

## 参与模型

| 模型 | 平台 | 特点 |
|------|------|------|
| **GLM-5.1** | SiliconFlow | 智谱最新旗舰，综合能力突出 |
| **MiniMax-M2.5** | SiliconFlow | MiniMax 旗舰，逻辑严谨 |
| **DeepSeek-V3** | SiliconFlow | DeepSeek 经典版，擅长推理 |
| **DeepSeek-V4-Pro** | DeepSeek 官方 | 深度思考模式，适合复杂分析 |

## 功能特性

- **完整上下文共享** — 所有模型始终看到完整的对话记录，不会丢失上下文
- **多轮深度讨论** — 支持无限轮次，每轮四个模型依次发言
- **随时插话** — 用户的追问和反馈会即时加入讨论流，模型围绕新输入继续
- **独立 API 通道** — SiliconFlow 和 DeepSeek 官方 API 分开配置
- **深色主题** — 四种颜色区分不同模型，阅读体验舒适
- **响应式设计** — 适配桌面和移动端

## 技术架构

```
app/
  index.html    — 单文件完整应用（HTML + CSS + JavaScript）
```

### 核心设计

**Transcript 机制：** 维护一个完整的对话记录数组 `transcript`，每条记录包含发言者（speaker）和内容（content）。每次调用模型时，通过 `buildMessagesFor(model)` 函数将完整 transcript 转换为 API 消息格式：

- 模型自己的发言 → `assistant` 角色
- 其他模型和用户的发言 → `user` 角色（前缀标注来源）

这样每个模型都能看到完整的讨论历史，实现真正的上下文共享。

## 使用方式

1. 打开 `app/index.html`
2. 点击「配置」按钮填入 API 密钥
   - **SiliconFlow 密钥：** 用于 GLM-5.1、MiniMax-M2.5、DeepSeek-V3（在 [cloud.siliconflow.cn](https://cloud.siliconflow.cn) 获取）
   - **DeepSeek 密钥：** 用于 DeepSeek-V4-Pro（在 [api.deepseek.com](https://api.deepseek.com) 获取）
3. 在输入框输入话题，按回车或点击发送
4. 四个模型会依次发表观点
5. 您可以随时追问，或点击「继续」开启新一轮讨论

## API 兼容性

本项目基于 OpenAI Chat Completions API 格式，兼容任何提供相同格式的 API 服务：

- SiliconFlow: `https://api.siliconflow.cn/v1`
- DeepSeek: `https://api.deepseek.com`

Base URL 均可在配置面板中自定义修改。

## 本地运行

无需构建工具，直接用浏览器打开即可：

```bash
# 方式一：直接打开
open app/index.html

# 方式二：本地服务器（推荐，支持 CORS）
cd ai-roundtable
npx serve app
```

## License

MIT
