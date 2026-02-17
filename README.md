# 飞书/Lark 示例代码

## 概述

本仓库提供示例代码，帮助开发者快速使用飞书/Lark能力。

## 工作原理

机器人通过 **WebSocket 长连接** 实现消息接收与回复：

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────┐
│  手机飞书    │ ←→  │  飞书服务器  │ ←→  │  你的程序(服务器) │
│   客户端     │     │             │     │  (运行代码的设备) │
└─────────────┘     └─────────────┘     └─────────────────┘
```

### 消息流转过程

1. 手机发送消息 → 飞书服务器
2. 飞书服务器 → 通过 WebSocket 推送到你的程序
3. 你的程序处理逻辑 → 调用 OpenAPI 发送回复
4. 飞书服务器 → 推送到手机客户端

### 两种接收方式

| 方式 | 特点 | 适用场景 |
|------|------|----------|
| **WebSocket 长连接** | 无需公网 IP，程序主动连接 | 开发测试、内网环境 |
| **Webhook HTTP 回调** | 需要公网可访问的 URL | 生产环境、服务器部署 |

> 本项目示例使用 WebSocket 长连接，程序可在任何能上网的设备上运行。

## 快速开始

- [快速开发机器人](robot_quick_start/python/README.zh.md)
- [快速开发网页应用](web_app_with_jssdk/python/README.zh.md)
- [快速实现网页应用免登](web_app_with_auth/python/README.zh.md)

## 机器人示例

- **回声机器人** - 回复收到的消息
  - [Go](echo_bot/go/README.md) | [Python](echo_bot/python/README.md) | [Java](echo_bot/java/README.md) | [Node.js](echo_bot/nodejs/README.md)
  
- **卡片交互机器人** - 带卡片消息的交互式告警机器人
  - [Go](card_interaction_bot/go/README.md) | [Python](card_interaction_bot/python/README.md) | [Java](card_interaction_bot/java/README.md) | [Node.js](card_interaction_bot/nodejs/README.md)

## React + Node.js 示例

- [网页应用免登](react_and_nodejs/web_app/README.zh.md)
- [机器人开发](react_and_nodejs/robot/README.zh.md)

## MCP (模型上下文协议) 示例

- **MCP 快速演示** - 本地 MCP 与 AI 集成
  - [概览](mcp_quick_demo/README.md) | [Go](mcp_quick_demo/go/README.md) | [Python](mcp_quick_demo/python/README.md) | [Java](mcp_quick_demo/java/README.md) | [Node.js](mcp_quick_demo/nodejs/README.md)
  
- **MCP 远程演示** - 远程/HTTP MCP 集成
  - [概览](mcp_quick_remote_demo/README.md) | [Go](mcp_quick_remote_demo/go/README.md) | [Python](mcp_quick_remote_demo/python/README.md) | [Java](mcp_quick_remote_demo/java/README.md) | [Node.js](mcp_quick_remote_demo/nodejs/README.md)
  
- **MCP 飞书机器人 Agent** - AI Agent 与飞书机器人集成
  - [Node.js](mcp_larkbot_demo/nodejs/README.md)

## 资源

- [飞书开放平台](https://open.feishu.cn/)
- [Lark 开发者](https://open.larksuite.com/)

## License

Apache 2.0
