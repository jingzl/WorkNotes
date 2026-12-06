---
tags:
  - LLM
  - new-api
---
# 1. 概述

**github**：[Calcium-Ion/new-api: AI模型接口管理与分发系统，支持将多种大模型转为OpenAI格式调用、支持Midjourney Proxy、Suno、Rerank，兼容易支付协议，可供个人或者企业内部管理与分发渠道使用，本项目基于One API二次开发。🍥 The next-generation LLM gateway and AI asset management system supports multiple languages.](https://github.com/Calcium-Ion/new-api)

**gitee**：[new-api: 基于 https://github.com/QuantumNous/new-api 进行本地化定制开发](https://gitee.com/turbig/new-api)，新开 tapi 分支，用于进行本地化开发。

基于OneAPI的二次开发，支持更多的模型协议。新一代大模型网关与AI资产管理系统。
**对比One-API**：[songquanpeng/one-api: LLM API 管理 & 分发系统，支持 OpenAI、Azure、Anthropic Claude、Google Gemini、DeepSeek、字节豆包、ChatGLM、文心一言、讯飞星火、通义千问、360 智脑、腾讯混元等主流模型，统一 API 适配，可用于 key 管理与二次分发。单可执行文件，提供 Docker 镜像，一键部署，开箱即用。LLM API management & key redistribution system, unifying multiple providers under a single API. Single binary, Docker-ready, with an English UI.](https://github.com/songquanpeng/one-api)

**主要特性**：请参见github README文件。
**模型支持（额外支持）**：
- 第三方模型 gpt （gpt-4-gizmo-*）
- Midjourney-Proxy(Plus)接口，对接文档
- 自定义渠道，支持填入完整调用地址
- Suno API 接口，对接文档
- Rerank模型，目前支持Cohere和Jina，对接文档
- Dify
- Coze等
可以在渠道中添加自定义模型gpt-4-gizmo-*，此模型并非OpenAI官方模型，而是第三方模型，使用官方key无法调用。
![](../../assets/NewAPI-20261205-1.png)
  

# 2. 部署实施
## 2.1 最新版本及要求
一般采用Docker部署，更为方便，在 docker-compose.yml 中指定具体的 TAG 版本，不要使用latest 标签。
最新版Docker镜像：calciumion/new-api:v1.0.0-rc.xxx  
默认账号root 密码123456
数据库要求：
- 本地数据库（默认）：SQLite（Docker 部署默认使用 SQLite，必须挂载 `/data` 目录到宿主机）

## 2.2 使用Docker Compose部署
1）Clone the project
```BASH
git clone https://github.com/QuantumNous/new-api.git
cd new-api
```
2）采用sqlite本地库进行部署
配置参考：
```BASH
# New-API 生产部署（单机低配 2C4G）
#
# 方案：单容器 + SQLite（内嵌，无需独立数据库）+ 无 Redis（自动内存限流）
# 反代：宿主机 Apache2 vhost 提供 HTTPS + SSE 流式 + WebSocket 升级
#
# 启动前：先编辑 tapidocs/.env 填入 SESSION_SECRET（openssl rand -hex 32）
#   mkdir -p data logs
#   docker compose up -d
#   docker compose logs -f new-api

services:
  new-api:
    image: calciumion/new-api:v1.0.0-rc.52   # 固定版本 tag，避免 latest 漂移
    container_name: new-api
    restart: unless-stopped
    command: --log-dir /app/logs
    ports:
      - "127.0.0.1:3000:3000"   # 仅监听本机，由 Apache 反代接入，不对外暴露 3000
    volumes:
      - ./data:/data            # SQLite 库与业务数据持久化（备份此目录即可）
      - ./logs:/app/logs
    environment:
      - TZ=Asia/Shanghai
      - NODE_NAME=new-api-node-1

      # 数据库/缓存：不设 SQL_DSN 自动用 SQLite，不设 REDIS_CONN_STRING 自动内存限流
      # （单实例无需 MySQL/PostgreSQL/Redis，省下 2C4G 上宝贵的内存）

      # ---- 2C4G 资源调优（默认连接池/缓冲区按大机器设定，必须下调）----
      - SQL_MAX_OPEN_CONNS=20          # 默认 1000，SQLite 下浪费连接与 fd
      - SQL_MAX_IDLE_CONNS=5           # 默认 100
      - RELAY_MAX_IDLE_CONNS=50        # 上游 HTTP 空闲连接池，默认 500
      - RELAY_MAX_IDLE_CONNS_PER_HOST=10  # 默认 100
      - MAX_REQUEST_BODY_MB=32         # 请求体上限，默认 128；传大图/音频可调回
      - STREAM_SCANNER_MAX_BUFFER_MB=16  # 流式扫描缓冲，默认 128
      - GOMEMLIMIT=1500MiB             # 给 Go GC 一个堆上限，防止吃满 4G 触发 OOM

      # ---- 安全（生产必改）----
      - SESSION_SECRET=${SESSION_SECRET}   # 从 tapidocs/.env 读取（已 gitignore，不入库）
      - SESSION_COOKIE_SECURE=true
      - SESSION_COOKIE_TRUSTED_URL=https://tapi.turbig.com
      - TRUSTED_PROXIES=127.0.0.1,172.16.0.0/12   # 覆盖本机与 Docker 桥接网关，让 X-Forwarded-For 生效

      # ---- 可选 ----
      # - STREAMING_TIMEOUT=300   # 流式无响应超时，默认 300 秒
      # - ERROR_LOG_ENABLED=true  # 错误日志落库

    healthcheck:
      test: ["CMD-SHELL", "wget -q -O - http://localhost:3000/api/status | grep -o '\"success\":\\s*true' || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3

```
3）运行及维护
```BASH
执行
docker compose up -d
停止服务
docker compose down
```
4）使用PostgreSql则进行相应调整即可。

# 3. 系统使用  
## 3.1 初始化
**1）端口配置**
本地使用端口 3000（可以根据需要修改），通过frp与域名进行对外发布。
**2）管理员账号**
首次打开，需要进行管理员账户的设置。
**3）选择模式**
企业内部或者个人，可以选择“自用模式”。这个配置可以在 **系统设置--运营设置--通用设置** 中修改。
**4）配置登录注册**
在 **系统设置--系统设置** 中 关闭新用户注册、密码注册

## 3.2 渠道管理
1）添加渠道，其中渠道密钥，如果是OLLAMA本地部署，则可以随便输入即可。其他GLM，QWEN等，需要输入对应的密钥。
然后选择该渠道中的模型。点击"获取模型列表"自动加载可用模型，或手动 输入自定义模型名称（因为有些在OLLAMA的模型名称，可能是自行定义）。

2）针对**阿里云百炼平台**（[https://bailian.console.aliyun.com/](https://bailian.console.aliyun.com/)），添加渠道时，如果使用官方地址，则不用填写baseURL，保持NewAPI的内置默认就行，否则容易出错。
注意：在百炼平台上可以查询到的模型，但在渠道中通过“获取模型列表” 无法查询到（可能只是查询到一部分模型），这个时候可以通过“自定义模型名称”，然后“填入”，然后在测试页面进行模型测试即可。

**token plan方式**：key类似：sk-sp-xxxxxx，在 API地址中填写：
https://token-plan.cn-beijing.maas.aliyuncs.com ，系统会自动补全。选择模型时使用快捷操作--**从上游获取**，从列表中选择模型即可。


## 3.3 设置价格
在系统设置--分组与模型定价设置 中选择渠道中的模型，进行定价设置。

## 3.4 令牌管理
添加令牌，设置相关的参数，比如过期时间等。

## 3.5 用户管理
根据需要管理用户。在用户管理里，可以对用户的剩余额度进行调整。

## 3.6 其他设置
可以在 系统设置 -- 其他设置 对系统名称、Logo、首页内容、关于、页脚等信息进行设置。






---
