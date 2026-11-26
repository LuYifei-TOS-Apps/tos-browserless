# Browserless for TOS

Browserless runs headless Chromium for rendering screenshots, PDF files, and controlled browser tests.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine.
2. In Docker Manager, open a terminal in the Browserless container and read `/home/blessuser/.tos-api-token`. Protect this token as a credential.
3. From a trusted client on the NAS, send a JSON POST request to `http://127.0.0.1:19181/chromium/screenshot`. Supply your token using the upstream API authentication parameter. A request body such as `{"html":"<p>Hello</p>","options":{"type":"png"}}` returns an image. For access from another machine, restrict the API to trusted clients through an authenticated TLS proxy. Endpoints can perform network requests from the NAS.
4. Back up the Docker volume mounted at `/home/blessuser` if you need to retain the token across installation, and protect that backup.

The upstream software is available under the SSPL or the Browserless Commercial License. Review the upstream license terms for your deployment.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。NAS 管理员可通过 Docker 管理器的容器终端读取 `/home/blessuser/.tos-api-token`。

API 默认仅绑定 NAS 本机回环端口 `19181`。本机受信任的客户端可调用 `/chromium/screenshot`。从其他设备访问时，请通过带身份验证的 HTTPS 代理授权具体客户端。此 API 能从 NAS 发起网络请求。保留挂载到 `/home/blessuser` 的 Docker 卷可延续令牌，备份需妥善保护。请按用途核对上游授权条款。

[Upstream / 上游项目](https://github.com/browserless/browserless) · [API documentation / API 文档](https://docs.browserless.io/enterprise/open-source) · [Upstream license / 上游许可证](https://github.com/browserless/browserless/blob/v2.64.4/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
