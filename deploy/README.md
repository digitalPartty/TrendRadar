# TrendRadar 部署说明（ora-vpn）

- 对外地址：https://trendradar.qmcy.us.ci （Cloudflare 橙云代理）
- 部署目录：`/opt/stacks/trendradar`
- 配置目录：`/opt/trendradar/config`（容器内只读挂载）
- 数据目录：`/opt/trendradar/output`（SQLite 与 HTML 报告）
- 容器端口：仅绑定 `127.0.0.1:8091`
- 运行环境：`/opt/stacks/trendradar/.env`（仅服务器保存，不入库）
- 定时任务：每 30 分钟抓取一次，时区 `Asia/Shanghai`
- 仓库已于 2026-12-31 脱离 fork 网络（GitHub 对热门 fork 的 Actions 调度限流，脱离后恢复自动部署）

## 更新

向 `master` 推送提交会自动触发部署。

同步上游 `sansan0/TrendRadar`：在 GitHub Actions 中手动运行 **sync-upstream** 工作流，
它会合并上游 `master` 并触发部署；也可以在本地执行：

```bash
git fetch upstream master
git merge upstream/master
git push origin master
```

`.github/workflows/deploy.yaml` 会构建 ARM64 镜像并推送到
`ghcr.io/digitalpartty/trendradar`，随后通过 `app-deploy` 自动部署。
