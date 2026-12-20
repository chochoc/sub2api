# 2026-12-20 官方 v0.2.30 同步

## 固定来源

| 角色 | 提交 |
| --- | --- |
| Fork 基线（`main` / `origin/main`） | `0ba54874cabf41ab73d48094bd0ddf44783e27fb` |
| 官方共同祖先 `v0.2.26` | `9494105c7e350937a61bd78b3f913a5a10867f58` |
| 官方目标 `v0.2.30` | `bbdd6de93857a7c3c1a678488f9a963ba4406896` |
| 同步时官方 `main`（不纳入） | `fd2cd2e02eb9d99059b4f32a175a044f060eb21f` |

官方 `v0.2.30` 于 2026-12-17 发布。同步分支 `sync/upstream-20261220-v0.2.30`；源码版本 `0.2.30-custom.1`。发布时应在已验证的 `main` 提交上创建同名 `v` 前缀标签。此次不自动合入 `main`，不打发布标签。

## 行为与冲突

- 保留 Fork 的 Chat 参数契约、`stop` 收尾和 `cached_tokens` presence。`backend/internal/service/gateway_forward_as_chat_completions.go` 同时保留上游 Anthropic 链路账号检查与 Fork 的契约校验。
- 上游更新 Anthropic 非流式断连计费、OpenAI SSE/WebSocket 失败与 usage 处理，以及 Composite 多平台候选池、Ollama Cloud 渠道监控、用户 Key 的 CC Switch 客户端选择、管理端用量清理预览。Key 模型测试继续通过原有网关鉴权和正常计费路径。
- `.github/workflows/release.yml` 采用上游打标签前校验 `VERSION` 的方式，不保留旧的发布后默认分支回写。`backend/cmd/server/VERSION` 使用定制版本；版本变动仍要求架构索引。
- `deploy/config.example.yaml` 同时保留 OpenCode User-Agent 说明与 Antigravity 的冷却配置；`deploy/docker-compose.dev.yml` 同时保留 Fork Chat 契约配置和上游 Antigravity 配置。
- Go 由 1.27.4 升至 1.27.5，随上游更新 `x/*` 依赖；前端锁定 DOMPurify 3.5.1、Vue I18n 与编译器 11.4.25。

## 配置、迁移与回滚

| 项目 | 默认与部署注意点 |
| --- | --- |
| `GATEWAY_NON_STREAM_CLIENT_DISCONNECT_TIMEOUT` | 默认 `1800` 秒，适用于 Anthropic 网关非流式断连后的计费等待。槽位在等待结束前不释放；等待上游响应头仍受原有超时限制。`0` 恢复断连即取消，可配置范围为 `30–3600` 秒。 |
| `GATEWAY_CODEX_VIDEO_READ_BRIDGE_ENABLED` | 默认 `false`。账号、渠道可覆盖。仅受支持的直连 OpenAI OAuth 路径暂存 MP4 与执行非流式桥接；需要按 `Authorization` 保持多实例亲和，并验收审核、配额与计费。 |
| `SIMPLE_MODE_GROUP_ISOLATION` | 默认 `false`；留空时遵循 YAML。启用后已绑定 Key 按组调度，未绑定 Key 仅用未分组账号。 |
| `GATEWAY_ANTIGRAVITY_FORWARD_BASE_URL` / `GATEWAY_ANTIGRAVITY_FALLBACK_COOLDOWN_SECONDS` | 空值使用内置端点选择逻辑或 YAML 冷却分钟数。冷却默认 1 分钟。 |
| `243_ollama_cloud_channel_monitor_provider.sql` | 新增文件，既有 SQL 不变。只扩大两张渠道监控相关表的 provider CHECK，无 DML；应监测 `ALTER TABLE` 获取锁及现有行校验的耗时。文件名含相同数字前缀不代表已经执行。 |

生产切换前须在预生产脱敏副本演练，备份并验证 PostgreSQL、Redis、实际配置/秘密及上一版固定镜像。回切应用以 `0ba54874c` 对应的可部署版本为目标；如已写入旧应用不支持的 provider/配置，或未确认旧应用可读，须执行应用和数据库联合恢复。代码层撤回使用新 revert 提交，不改写共享历史。

## 验证结果

| 检查 | 本地实际结果 |
| --- | --- |
| 后端 | `make -C backend test-unit`、`make -C backend test`（`go test ./...`、golangci-lint）通过；重新生成 Wire 无差异。 |
| 前端 | pnpm 9.15.9 frozen 安装、lint、类型检查通过；`make test-frontend` 关键测试 31 个文件 / 659 项通过；Vitest 全量 407 个文件 / 3,491 项通过。 |
| 构建 | 根目录 `make build` 通过，Vite 报包体大小警告；普通二进制 `-version` 为 `0.2.30-custom.1`。另行通过 `go test -tags embed ./internal/web` 和 `CGO_ENABLED=0 go build -tags embed ./cmd/server`。 |
| 工具与部署脚本 | 架构索引工作区及暂存区、门禁自测 14 项、差异空白检查通过；发布工具 12 项在 Bash 5.2 和临时 Python 依赖环境下通过；Compose 网关变量、安全、运行资源检查，以及 Apple 容器脚本回归和 Caddy 缓存策略检查通过。 |
| 容器集成 | `make -C backend test-integration` 退出码为 0，但本机无 Docker，仓储 Testcontainers 测试实际跳过。Compose simple-mode 环境检查也因缺 Docker 未完成；应由有容器环境的 CI 运行。 |

### 隔离迁移演练

使用临时 PostgreSQL 18.6、Redis 7.4.6 和构造数据，旧嵌入版 `030ca62c9` 与官方 `v0.2.26` 共用迁移基线。已验证旧库升级（305 → 306 条迁移）、新版本重启、在未写入新 provider 数据时回切旧应用、以及新版本空库引导；各阶段的健康检查、嵌入页面及管理员登录通过。两条新约束均已验证，原 305 条迁移校验和及测试余额保持不变。未单独测量新增 SQL 的执行或锁等待耗时，空表演练也不能代表生产表的校验和锁开销。

尚未完成生产脱敏副本演练、发布镜像验证、真实渠道与 MaaS 核心业务验收。推送评审分支后仍须通过 CI 和人工评审；完成预生产验收与备份恢复验证前不得发布或部署。
