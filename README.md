# Uptime Kuma

自托管的网站与在线服务可用性监控工具。

上游 https://github.com/louislam/uptime-kuma

提交 949f45d0deb5a2d16631e8b4cf1c3e0ac25a8b05

镜像 registry.lazycat.cloud/peter/louislam/uptime-kuma:34146f60b435d2cb

发布策略：接入 `lazycat-action` 自动检查上游更新、构建 `.lpk` 并按配置提交商店审核（`.github/workflows/update.yml`）。

本地构建命令为 `lzc-cli project build`。
