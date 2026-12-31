# TrendRadar 部署说明（ora-vpn）

- 对外地址：https://trendradar.qmcy.us.ci （Cloudflare 橙云代理）
- 部署目录：`/opt/stacks/trendradar`
- 配置目录：`/opt/trendradar/config`（容器内只读挂载）
- 数据目录：`/opt/trendradar/output`（SQLite 与 HTML 报告）
- 容器端口：仅绑定 `127.0.0.1:8091`
- 运行环境：`/opt/stacks/trendradar/.env`（仅服务器保存，不入库）
- 定时任务：每 30 分钟抓取一次，时区 `Asia/Shanghai`

## 更新

在 GitHub 仓库执行 **Sync fork → Update branch**，或向 `master` 推送提交。
`.github/workflows/deploy.yaml` 会构建 ARM64 镜像并推送到
`ghcr.io/digitalpartty/trendradar`，随后通过 `app-deploy` 自动部署。
