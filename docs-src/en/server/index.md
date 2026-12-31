---
title: "Halo Server quickstart: run Halo as a service"
description: "Halo Server quickstart: run Halo as a service on Linux, open the desktop interface in a browser, and call its API from your systems."
type: how-to
audience: [developer, admin]
platforms: [server]
---

# Halo Server quickstart

Halo Server is the headless server form of Halo and the same app as the desktop one: it runs Halo's main process headless in a Linux container (`HALO_SERVER_MODE=1`), opens no window, and serves the HTTP API and WebSocket instead. Use conversations, tasks and Digital Humans in a browser or call the API from your back end. The default server profile uses Custom API for models. After sign-in, check the engine in **Settings › Advanced** and connect a team gateway in **Settings › Federation Gateway**. **System** and **Remote Access** are desktop-only.

**One instance shares one set of data.** The access password grants administrator privileges. Keep it on your back end and authenticate your users there. See the [integration guide](/en/server/integration).

## Before you start {#before-you-start}

You need a Linux server that runs Docker with at least 4–8 GB of memory, Node.js (Halo does not publish a server image, so you build the app bundle from source), and your own model endpoint and key. See [Deploy with Docker](/en/server/deployment-docker#before-you-start) for the full requirements.

## 1. Build and run {#run}

Build on Linux x64 with Node.js 22.14.0 or later. Supply these variables through your deployment platform's secret manager or export them in your current shell. Each `-e` reads the environment variable of the same name.

- `HALO_REMOTE_PASSWORD`: generate one with `openssl rand -hex 24` and store it securely. There is no default password.
- `HALO_AI_API_URL`, `HALO_AI_API_KEY`, `HALO_AI_MODEL`: the base URL (for example `https://ai-gateway.example.com/v1`), key and model ID for your OpenAI-compatible gateway.

```bash
git clone https://github.com/openkursar/hello-halo.git
cd hello-halo
npm ci
npm run build:server
docker build -t halo-server deploy/server

: "${HALO_REMOTE_PASSWORD:?Export a random access password}"
: "${HALO_AI_API_URL:?Export your gateway base URL}"
: "${HALO_AI_API_KEY:?Export your gateway API key}"
: "${HALO_AI_MODEL:?Export your model ID}"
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

Data persists in `/srv/halo-data` on the host. This example publishes the port only on that host. From another computer, use an HTTPS reverse proxy with WebSocket support or forward the port over SSH. Don't expose the plain HTTP port to the internet.

For what each option does, the `docker compose` form and the base image, see [Deploy with Docker](/en/server/deployment-docker).

## 2. Open the interface {#open}

Open `http://127.0.0.1:8080` in a browser and sign in with the access password. You see the same Halo interface as on the desktop: workspaces, tasks, Digital Humans and tool calls are all there.

## 3. Verify the service {#verify}

Check that the service is up (public endpoint, no password needed):

```bash
curl http://127.0.0.1:8080/api/remote/status
```

Output:

```json
{"success":true,"data":{"active":true,"clients":0,"version":"1.0.0"}}
```

Check the access password:

```bash
curl -X POST http://127.0.0.1:8080/api/remote/login \
  -H "Content-Type: application/json" \
  -d '{"token":"<YOUR_ACCESS_PASSWORD>"}'
```

Output:

```json
{"success":true}
```

::: done
When you can sign in from the browser and see the Halo interface, Halo Server is running. Back-end programs skip the sign-in page and send `Authorization: Bearer <YOUR_ACCESS_PASSWORD>` with every request; see the [HTTP API overview](/en/developers/api/).
:::

Halo Server is a stateful, single-instance service (SQLite, files and in-memory sessions). For more capacity, give the one instance more CPU and memory rather than adding instances: several instances each hold their own state and drift apart. See [Serverless deployment](/en/server/deployment-faas#scaling) for details.

## Next steps {#next-steps}

- [Halo Server configuration](/en/server/configuration): connect your model gateway, set the access password, persist data
- [Deploy with Docker](/en/server/deployment-docker): `docker compose`, volumes and resource sizing
- [Halo Server integration guide](/en/server/integration): use Digital Humans as the AI back end of your systems
