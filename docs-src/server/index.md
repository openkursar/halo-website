---
title: "Halo Server 快速开始：把 Halo 作为服务运行"
description: "Halo Server 快速开始：几条命令把 Halo 作为服务运行在 Linux 上，用浏览器打开和桌面版一样的界面，并让后台系统调用它的 API。"
type: how-to
audience: [developer, admin]
platforms: [server]
---

# Halo Server 快速开始

Halo Server 是 Halo 的无头服务端形态，和桌面版是同一套应用：它在 Linux 容器里以无头模式运行 Halo 主进程（`HALO_SERVER_MODE=1`），不打开窗口，改为提供 HTTP API 和 WebSocket。你可以在浏览器里使用会话、任务和数字人，或由后台系统调用 API。默认服务端配置使用自定义 API 接入模型，登录后可以在 **设置 › 高级** 查看引擎，在 **设置 › 联邦网关** 连接团队网关。**系统** 和 **远程访问** 只在桌面端显示。

**一个实例是一套共享数据。** 访问密码授予管理权限，不要把它分发给业务用户。多人使用时，由你自己的后端鉴权，参见[集成指南](/server/integration)。

## 开始之前 {#before-you-start}

你需要一台能运行 Docker、内存至少 4–8 GB 的 Linux 服务器，装好 Node.js（Halo 不提供现成的服务端镜像，要从源码生成应用包），再准备好你自己的模型端点和密钥。完整要求见 [Docker 部署](/server/deployment-docker#before-you-start)。

## 1. 构建并运行 {#run}

在 Linux x64 主机上用 Node.js 22.14.0 或更高版本构建。先通过部署平台的密钥管理功能，或在当前终端中导出以下变量。命令中的 `-e` 直接读取同名环境变量。

- `HALO_REMOTE_PASSWORD`：用 `openssl rand -hex 24` 生成并妥善保存。没有默认密码。
- `HALO_AI_API_URL`、`HALO_AI_API_KEY`、`HALO_AI_MODEL`：OpenAI 兼容网关的完整基础地址（例如 `https://ai-gateway.example.com/v1`）、密钥和模型 ID。

```bash
git clone https://github.com/openkursar/hello-halo.git
cd hello-halo
npm ci
npm run build:server
docker build -t halo-server deploy/server

: "${HALO_REMOTE_PASSWORD:?请导出随机访问密码}"
: "${HALO_AI_API_URL:?请导出网关地址}"
: "${HALO_AI_API_KEY:?请导出网关密钥}"
: "${HALO_AI_MODEL:?请导出模型 ID}"
docker run -d --name halo-server \
  -p 127.0.0.1:8080:8080 \
  -v /srv/halo-data:/data \
  -e HALO_DATA_DIR=/data \
  -e HALO_REMOTE_PASSWORD \
  -e HALO_AI_PROVIDER=openai \
  -e HALO_AI_API_URL \
  -e HALO_AI_API_KEY \
  -e HALO_AI_MODEL \
  halo-server
```

数据保存在宿主机的 `/srv/halo-data`。示例只在宿主机本地开放端口；从其他电脑访问，请设置支持 WebSocket 的 HTTPS 反向代理，或先建立 SSH 端口转发。不要直接把明文 HTTP 端口暴露到公网。

每个参数的含义、`docker compose` 写法和基础镜像见 [Docker 部署](/server/deployment-docker)。

## 2. 打开管理界面 {#open}

用浏览器打开 `http://127.0.0.1:8080`，输入访问密码登录。你看到的是和桌面版一样的 Halo 界面：工作区、任务、数字人和工具调用都在。

## 3. 验证服务 {#verify}

服务在线检查（公开接口，无需密码）：

```bash
curl http://127.0.0.1:8080/api/remote/status
```

输出：

```json
{"success":true,"data":{"active":true,"clients":0,"version":"1.0.0"}}
```

校验访问密码：

```bash
curl -X POST http://127.0.0.1:8080/api/remote/login \
  -H "Content-Type: application/json" \
  -d '{"token":"<YOUR_ACCESS_PASSWORD>"}'
```

输出：

```json
{"success":true}
```

::: done
浏览器里登录成功、看到 Halo 界面，就说明 Halo Server 已经在运行。后台程序不需要登录页，每个请求都带上 `Authorization: Bearer <YOUR_ACCESS_PASSWORD>` 即可调用 API，见 [HTTP API 概览](/developers/api/)。
:::

Halo Server 是有状态的单实例服务（SQLite、文件和内存中的会话）。需要更多算力时给单个实例更多 CPU 和内存，不要横向扩容：多个实例各持一份状态会造成数据分裂。细节见 [Serverless 部署](/server/deployment-faas#scaling)。

## 下一步 {#next-steps}

- [Halo Server 配置](/server/configuration)：接入自有模型网关、设置访问密码、持久化数据
- [Docker 部署](/server/deployment-docker)：`docker compose`、数据卷和资源规格
- [Halo Server 集成指南](/server/integration)：把数字人作为你的业务系统的 AI 后端
