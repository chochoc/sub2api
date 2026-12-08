# 2026-12-08 官方 v0.2.26 同步

> 官方 `v0.2.26` 已合并到本地同步分支。以下记录涵盖本机验证，现有服务和生产环境维持原版本。

## 1. 固定来源与范围

| 项目 | 来源 |
| --- | --- |
| Fork 当前基线 | `0f5fe688d`，本地定制版本 `0.2.24-custom.1` |
| 官方共同基线 | `328db26f4`，官方 `v0.2.24` 后的共同提交 |
| 官方目标 | `v0.2.26`，`9494105c7e350937a61bd78b3f913a5a10867f58` |
| 同步分支 | `sync/upstream-20261208-v0.2.26` |
| 合并提交 | `e3afd2516` |
| 定制源码版本 | `0.2.26-custom.1` |

本次使用正式稳定标签，不追随标签后的官方 `main`。官方标签提交中的 `backend/cmd/server/VERSION` 仍为 `0.2.25`，这是官方发布流程在打标签后同步版本文件产生的差异。本 Fork 使用目标标签版本加定制后缀，避免把定制构建标记成纯官方版本。

## 2. 主要变化与兼容边界

- Chat、Responses 和 Anthropic 协议转换补齐工具调用、截断收尾、JSON arguments、流式工具名和 usage 处理；保留本 Fork 的 OpenAI Chat 契约、stop 和 `cached_tokens` presence 约束。
- OpenAI/Codex、Kimi、Antigravity、OpenCode 和 Command Code 增加模型、路由、图片能力、reasoning 与配额处理；新增 Antigravity 思考摘要配置默认关闭。
- 图片安全拒绝进入风控留证链路，内容审核异步队列改为按需分配；账户和运维页面增加上游错误统计、实际响应模型和代理/用量展示。
- 官方依赖更新为 `github.com/gorilla/websocket` 的指定版本。迁移目录与 Fork 基线逐字节一致。迁移 `250` 保留 Fork 原有文件内容，与上游文件仅相差末尾空行。
- 保留 API Key 模型测试、管理工具、部署脚本、架构索引门禁和插件边界文档。

## 3. 冲突与装配

唯一文本冲突是 `backend/cmd/server/VERSION`，已采用 `0.2.26-custom.1`。其余 Wire、配置、协议转换和路由变更由 Git 自动合并后按相邻实现复核。重新生成 Wire 后，输出与合并结果一致。

## 4. 迁移、配置与回滚

本次升级没有新增数据库迁移或修改历史 SQL。`GATEWAY_ANTIGRAVITY_GEMINI_OMIT_INCLUDE_THOUGHTS` 默认关闭。`OPENCODE_USER_AGENT_VERSION` 可在进程启动时覆盖三段数字的版本号，默认使用 `1.19.6`。四套 Compose 均传入这两个变量。OpenAI 网络不可达冷却缩短至 30 秒，代理凭据拒绝仍冷却 10 分钟。

若需撤回已经合入稳定分支的变更，使用新的 revert 提交撤回部署配置补充和合并提交，合并提交以 Fork 父提交为主线。应用回切目标为 `0f5fe688d` 对应的固定版本。生产升级前备份 PostgreSQL、Redis、实际配置和当前固定版本，并在脱敏副本演练后再执行部署。

## 5. 验证记录

| 检查 | 结果 |
| --- | --- |
| Go 生成、测试和 lint | `go generate ./cmd/server` 输出一致。`make -C backend test-unit` 和 `make -C backend test` 通过，lint 报告 0 项问题。覆盖 Chat 契约、协议转换、路由、计费、MCP 和插件。默认 Go 代理超时后使用 `goproxy.cn` 下载锁定依赖。 |
| 前端 | Node 24 和 pnpm 9.15.9 下 frozen-lockfile 安装、lint、类型检查、关键测试、全量 Vitest 和构建通过。全量共 400 个文件、3,350 项测试，含 API Key 模型测试。Vite 报告分块大小和混合导入提示。 |
| 构建与嵌入 | `make build`、`make build-frontend`、`go test -tags embed ./internal/web` 和带 `embed` 标签的后端构建通过。 |
| 部署与管理工具 | Compose 网关环境、安全和运行资源检查通过，两套管理工具共 27 项测试通过。 |
| 隔离 PostgreSQL / Redis | 用基线程序初始化旧库并写入测试余额。新版升级与重复启动、旧版回切和新版空库初始化通过。两库各有 305 条迁移记录，迁移文件名与校验和集合一致。测试余额保持，升级后验证了管理员登录、HTTP 健康检查和嵌入页面。 |
| 变更门禁 | `git diff --check`、工作区和暂存区架构索引检查通过。索引工具 14 项自测通过。 |

本机缺少 Docker，repository 的 Testcontainers 迁移集成测试自动跳过。隔离应用冒烟使用构造数据，未执行真实供应商调用、生产库副本或生产发布验证。同步分支留在本机供评审。
