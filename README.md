# xianyu-images-mirror

Automated `linux/amd64` container image mirror from `registry.cn-shanghai.aliyuncs.com/zhinian-software` to GitHub Container Registry (`ghcr.io`).

- Runs every 4 hours via GitHub Actions (`schedule`) and supports manual trigger (`workflow_dispatch`).
- Compares upstream `linux/amd64` manifest digests via `crane digest` before copying, skipping unchanged images in seconds.
