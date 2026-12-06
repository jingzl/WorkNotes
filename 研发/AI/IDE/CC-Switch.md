# 1. 概述

**github**：[farion1231/cc-switch: A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode, OpenClaw, Gemini CLI & Hermes Agent. Only official website: ccswitch.io](https://github.com/farion1231/cc-switch)

**官网**：[CC Switch 官方网站 - AI 编程工具统一管理平台](https://ccswitch.io/zh/)

一款**国产开源的 AI 模型路由代理工具**，主要解决不同 AI 客户端（如 Codex、Claude Code、OpenClaw 等）与国产大模型之间的 API 协议不兼容问题。

CC Switch 是一款跨平台桌面应用，专为使用 AI 编程工具的开发者设计。它帮助你统一管理 **Claude Code**、**Claude Desktop**、**Codex**、**Gemini CLI**、**OpenCode**、**OpenClaw** 和 **Hermes** 等受管应用的配置。

# 2. 安装及配置

## 2.1 安装

1）直接在github的Release页面下载最新版本，Win11平台，下载 CC-Switch-vx.x.x-Windows.msi。
2）双击运行安装完毕，运行即可。可以针对ClaudeCode、CodeX等设置路由。
**参考文档**：[快速入门 - CC Switch 文档](https://ccswitch.io/zh/docs?section=getting-started)

## 2.2 配置
针对Claude、CodeX等进行代理配置。注意请求API格式的转换。
**1）添加供应商**
每个供应商，只能配置一个模型，可以直接在界面上修改 config.toml 内容。
如果针对一个供应商，比如 百炼平台，可以多添加几次供应商即可。

# 3. 使用
## 3.1 开发平台
使用CC-Switch可以对本机的各种开发工具的路由及配置进行统一管理，比如ClaudeCode、Codex、Github Copilot CLI等，可以在此进行升级管理。

## 3.2 VSCode
### 3.2.1 CodeX插件
在VSCode中，ctrl + shift + P，打开设置。
![](../../assets/cc-switch-20261206184626.png)

针对CodeX进行配置：
```BASH
"codex.apiKey": "cc-switch",
"codex.baseUrl": "http://127.0.0.1:15721/v1"
```
写入CC-Switch的代理地址，apiKey随意填写即可。

问题参考：博客：[VSCode+CodeX扩展无法启动及关联github copilot影响-CSDN博客](https://blog.csdn.net/james506/article/details/163605963)





---
