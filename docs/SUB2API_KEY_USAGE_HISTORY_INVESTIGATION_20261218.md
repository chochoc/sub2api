# Sub2API Key 用量历史调查（2026-12-18）

本文记录 2026 年 12 月 18 日对生产实例中名称包含 `szhy` 的 API Key 所做的只读调查。业务时间统一为北京时间（`Asia/Shanghai`，UTC+08:00），金额为 USD，按用量明细的 `actual_cost`（管理 API 汇总字段为 `total_actual_cost`）统计。

## 1. 结论

- Key `27`（`szhy_wangpeng_codex`）在生产用量明细中最早只查到 **2026-09-20 13:58:44.594488**。这是当前保留窗口内该 Key 的首笔，并非该 Key 的首次使用。
- 升级备份中找到了 Key `27` 更早的用量，首笔为 **2026-08-07 00:48:24.241700**，实际消费 **$0.01758240**。网关在约 3 秒前开始处理的是同一个请求，不是额外一笔用量或扣费。
- Key `27` 的互不重叠明细合计 **29,011 条、$1,834.38408416**，最后一笔可确认的用量是 **2026-11-11 01:40:11.355416**。生产计费去重表独立核对了条数，不能用来计算金额。
- 全站目前能确认的最早逐笔用量是 **2026-07-22 22:47:59.572192**，来自升级备份。这个时间不代表服务上线日期，也不能证明此前没有流量。

## 2. 查询操作与证据来源

以下是本次操作的顺序和证据来源，不是原始审计日志转储。调查没有写入生产数据库、修改配置或恢复备份。

| 顺序 | 只读操作 | 得到的证据 |
| --- | --- | --- |
| 1 | 管理 API：`GET /api/v1/admin/usage/search-api-keys?q=szhy` | 找到当前名称匹配、未软删除的 Key `17`、`27`，两把 Key 均属用户 `1`。搜索按当前名称匹配，不区分大小写，最多返回 30 条，不包含旧名称或已软删除的 Key。 |
| 2 | 管理 API：按 `api_key_id` 查询 `GET /api/v1/admin/usage`，按 `created_at` 升、降序分别取首尾；查询 `GET /api/v1/admin/usage/stats` | 得到当时生产明细的首尾及金额快照。统计接口不指定完整日期区间时默认是今天；它不读取历史备份。 |
| 3 | 经授权 SSH 只读查询生产 PostgreSQL 数据库 `sub2api`，检查 `api_keys`、`usage_logs`、`usage_cleanup_tasks` 和运行配置 | 补查到已软删除的 Key `29`（`szhy_wangpeng_aws`），删除时间为 **2026-08-22 11:57:05**；核实 Key `27` 的创建时间、生产明细保留下界以及清理任务表为空。按 `api_keys.name` 补查仍不能追溯已改掉的旧名称。 |
| 4 | 找到本次实例的本地升级备份 `/var/backups/sub2api/upgrade-20260927T034718Z/database.dump`，用 `pg_restore` 将 `public.usage_logs` 数据输出到标准输出并解析 | 这是此次找到的最早本地数据库备份，其中有 **323,100** 条全站用量明细。只读取快照数据，没有把转储导入生产库。 |
| 5 | 只读查询生产 `usage_billing_dedup`，并检查 `journalctl -u sub2api.service` 中 Key `27` 从创建到首笔计费的网关事件 | 通过请求 ID、Key ID 和时间核对首笔请求，独立对照历史条数。全站去重表最早记录与备份中全站最早明细落在同一秒。 |

### Key `27` 首笔请求时间线

| 北京时间 | 来源 | 记录内容 |
| --- | --- | --- |
| 2026-08-07 00:09:33.802422 | 生产 `api_keys.created_at` | Key 创建时间，不是用量或扣费时间。 |
| 2026-08-07 00:48:21.302818 | systemd 网关日志 | `security_audit.gateway_check_start`；`POST /responses`，模型 `gpt-5.6-terra`。这是最早能明确归属该 Key 的网关请求起点。 |
| 2026-08-07 00:48:24.241700 | 升级备份 `usage_logs` | 首笔用量明细 ID `42562`，模型 `gpt-5.6-terra`，实际消费 `$0.01758240`。 |
| 2026-08-07 00:48:24.241962 | 生产 `usage_billing_dedup` | 首个计费去重记录，`request_id` 的 `client:` 后缀与网关事件的 `client_request_id` 一致。 |

从创建到首笔计费，在已查资料中未发现更早的独立请求或扣费；不能据此排除未写日志或未计费的尝试。生产 `api_keys.last_used_at` 曾显示 **2026-12-17 11:57:19**，它不等同于最后一笔用量明细或扣费时间。

## 3. 各 Key 的实际消费

| Key | 统计口径 | 用量条数 | 实际消费（USD） | 可见范围（北京时间） |
| --- | --- | ---: | ---: | --- |
| `27` `szhy_wangpeng_codex` | 生产现存明细 | 14,702 | 427.92485884 | 2026-09-20 13:58:44.594488 至 2026-11-11 01:40:11.355416 |
| `27` | 升级备份中严格早于生产首笔的明细 | 14,309 | 1,406.45922532 | 从 2026-08-07 00:48:24.241700 起 |
| **`27`** | **以上两段合计** | **29,011** | **1,834.38408416** | **2026-08-07 00:48:24.241700 至 2026-11-11 01:40:11.355416** |
| `17` `szhy_codex` | 当时生产 API 查询快照 | 3,600 | 295.68903696 | 2026-09-23 21:04:37 至 2026-12-18 10:23:31 |
| `17` + `27` | 同一次生产 API 查询的两把 Key 合计，不含备份 | 18,302 | 723.61389580 | 当时可查询的生产明细 |
| `29` `szhy_wangpeng_aws` | 升级备份可见明细；该 Key 已软删除 | 255 | 97.72455200 | 2026-08-11 17:02:09 至 2026-08-15 23:05:57 |

- Key `27` 生产首笔明细 ID 为 `285945`，模型 `gpt-5.6-terra`，实际消费 `$0.02225040`；最后一笔明细 ID 为 `618652`，模型 `gpt-6.1-sol`，实际消费 `$0.00632000`。
- Key `27` 的备份段用生产首笔的**完整时间戳**作为不包含该时刻的上界，不能把整个备份和生产明细直接相加。生产计费去重表里，该 Key 在 2026-09-19 零点以前也有 14,309 条，总计 29,011 条，与合并明细核对一致。金额来自两段用量明细。
- Key `17` 在备份中至少可追溯到 **2026-08-03 18:50:55**，调查时仍有新用量；表中数字不是其历史累计。Key `29` 的金额只代表已找到的备份明细。不能把表中不同口径的行相加当作所有 `szhy` Key 的历史总消费。

## 4. 保留清理与归档边界

本次实例的运行配置未覆盖逐笔用量默认 **90 天**的保留期。以调查日 2026-12-18 回推 90 天，边界是 **2026-09-19**。生产 `usage_logs` 全站现存最早一条是 **2026-09-19 08:23:00.695167**；当天没有 Key `27` 的现存明细，因此该 Key 的生产查询从 9 月 20 日开始。`usage_cleanup_tasks` 当时为零。配置、清理实现和生产明细边界共同支持定时保留清理是主因，但本次没有查到逐批删除的审计记录，不能据此还原具体清理次数或时间。

| 数据来源 | 保留或归档方式 | 可用于什么 |
| --- | --- | --- |
| `usage_logs` | 定时任务按服务端配置时区的自然日边界清理过期明细。该清理路径不把完整明细转存到计费去重归档表。 | 查现存逐笔用量、模型、费用及汇总；管理用量 API 读不到已清理的旧明细。 |
| `usage_billing_dedup`、`usage_billing_dedup_archive` | 计费去重单独保留；过期记录按实现移入去重归档。归档保留请求 ID、Key ID、指纹和时间等去重信息，不保留完整用量和金额。 | 核对请求是否有去重记录、发生时间和条数；不能恢复原始用量或用来加总消费。 |
| 本地升级数据库转储 | 本次找到的是一次升级前留下的 PostgreSQL 快照，不等同于定期自动归档。 | 只读提取快照时仍存在的历史明细，按 `actual_cost` 复核。未证实存在更早的离线或云备份，不能断言历史可恢复范围已查尽。 |

源码入口：[默认配置](../backend/internal/config/config.go)、[保留期与运行时覆盖](../backend/internal/service/dashboard_aggregation_service.go)、[明细清理与去重归档](../backend/internal/repository/dashboard_aggregation_repo.go)、[管理用量查询](../backend/internal/handler/admin/usage_handler.go)、[Key 名称搜索](../backend/internal/repository/api_key_repo.go)。

## 5. 只读复核示例

使用已授权的管理员会话发送以下 GET 请求。全站 `usage.read` 权限的受限管理员密钥可用于明细和统计，但该权限不包含名称搜索。列表与统计应使用同一 Key、时区和日期区间；统计的 `end_date` 包含该自然日，示例窗口用于覆盖本次快照中的全部现存明细。

```text
GET /api/v1/admin/usage/search-api-keys?q=szhy
GET /api/v1/admin/usage?api_key_id=27&sort_by=created_at&sort_order=asc&page=1&page_size=1&start_date=2026-07-01&end_date=2026-12-18&timezone=Asia%2FShanghai
GET /api/v1/admin/usage?api_key_id=27&sort_by=created_at&sort_order=desc&page=1&page_size=1&start_date=2026-07-01&end_date=2026-12-18&timezone=Asia%2FShanghai
GET /api/v1/admin/usage/stats?api_key_id=27&start_date=2026-07-01&end_date=2026-12-18&timezone=Asia%2FShanghai
```

有经授权的只读数据库访问时，可核对现存明细和去重记录。以下查询反映执行当时的数据库状态，不会重现已经被轮转掉的 2026-12-18 快照。

```sql
BEGIN READ ONLY;
SET LOCAL TIME ZONE 'Asia/Shanghai';

SELECT id, name, user_id, created_at, deleted_at, last_used_at
FROM api_keys
WHERE name ILIKE '%szhy%'
ORDER BY id;

SELECT COUNT(*), MIN(created_at), MAX(created_at), SUM(actual_cost)
FROM usage_logs
WHERE api_key_id = 27;

SELECT COUNT(*), MIN(created_at), MAX(created_at)
FROM usage_billing_dedup
WHERE api_key_id = 27;

ROLLBACK;
```

对于已有转储，先通过 `pg_restore --list "$BACKUP_DUMP"` 核对目录项，再按下例将表数据流向受控解析器。若目录列出分区子表的数据项，选入相关分区后再汇总。不要把 stdout 导入生产数据库或把明细原文提交到仓库。

```bash
pg_restore --data-only --schema=public --table=usage_logs --file=- "$BACKUP_DUMP"
```
