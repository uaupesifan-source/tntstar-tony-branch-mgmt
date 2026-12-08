# Hub 路径与入库状态核对

- 核对时间：2026-12-08 18:16–18:20 北京时间（Asia/Shanghai）
- 仓库：https://github.com/uaupesifan-source/tntstar-skills （main，HEAD 4302aed，2026-12-08 18:15 北京时间）
- 方式：只读（git clone --depth 5 到 /tmp/hub-src-1816 + GitHub API）。未推仓、未改仓。

## 1. 分支部门管理技能

| 项 | 值 |
|---|---|
| 页面 | https://github.com/uaupesifan-source/tntstar-skills/blob/main/skills/branch-bot-dept-mgmt.md |
| 原文 | https://raw.githubusercontent.com/uaupesifan-source/tntstar-skills/main/skills/branch-bot-dept-mgmt.md （HTTP 200，784 字节） |
| 新增提交 | 912389c，2026-12-08 18:05:21 北京时间，作者 uaupesifan-source，“Add skill: branch-bot department management, enterprise planning, data employee management as long-term capability”（+24 行） |
| sha256 | `558c043993c8ccb8fd757b29c8fc35cfae0f2a74d817eceea2a7af2608fad9f8` |
| 署名头 | **无**（文件以 `# 分支 Bot 部门管理…` 开头） |
| CATALOG.md | **未登记** |
| registry/skills-catalog.json | **未登记** |
| 标签 | **需小改 / 未完全入库** |

原文要点：定位＝分支 Bot 负责人对部门管理、企业规划、数据员工管理的长期能力；边界＝L1 / DESIGN_ONLY、不直接改生产、结论交分流官或 Tony总监、不接触密钥；维护＝DFY-17 / 分支 Bot 负责人。

## 2. CATALOG 对账（本地离线复算）

Hub `tools/catalog_check.py` 通过 GitHub API 读取，本轮运行 20 秒超时（退出码 124），未取得其输出。改用同一判定规则在本地克隆上离线复算：

| 类目 | 目录文件数 | 台账行数 | 结果 |
|---|---|---|---|
| editing | 5 | 5 | OK |
| architecture | 2 | 2 | OK |
| infra | 3 | 3 | OK |
| data | 0 | 0 | OK |
| skills | 12 | 10 | **MISMATCH** |

skills 目录 12 份中，不在 CATALOG 的有 2 份：
- `skills/branch-bot-dept-mgmt.md`（912389c，18:05）
- `skills/mail-channel-check/SKILL.md`（4302aed，18:15）

CATALOG 最后一次更新是 1e43b45（17:52），早于这两份新增。这与 Hub 自身规则一致：“新增必须同时在文件与本表登记，否则不算入库”（PROVENANCE.md 第五节）。

限制：离线复算不是官方脚本输出；官方 `catalog_check.py` 本轮结果 UNKNOWN（超时）。

## 3. 相关的 Hub 文件（名册 / 分流 / 部门 / 运维）

| 路径 | 内容 | 与本机能关系 |
|---|---|---|
| https://github.com/uaupesifan-source/tntstar-skills/blob/main/skills/governance/README.md | governance 九域说明：制度、执行令、审批链、验收口径、日报与回执规范；现有归属 local-ops | 可作本机能的 Hub 归类目录（建议，未执行） |
| https://github.com/uaupesifan-source/tntstar-skills/blob/main/skills/communication/README.md | 邮件路由、回执格式、口述归一化 | 邮件交接规则归类 |
| https://github.com/uaupesifan-source/tntstar-skills/blob/main/skills/local-ops.md | 本地运维纪律：固定动作不花模型、费用不估算、通知不刷屏、七段日报、Skill 接收四步 | 每日状态与本地技能优先的来源 |
| https://github.com/uaupesifan-source/tntstar-skills/blob/main/skills/mail-channel-check/SKILL.md | 邮件链路核验：读不到 ≠ 没有 | 邮件回执规则来源；同样未登记 CATALOG |
| https://github.com/uaupesifan-source/tntstar-skills/blob/main/packs/tntstar-dispatch-normalizer/SKILL.md | 调度归一化：一张任务卡一个 owner 和一个 executor；不主备双发 | 唯一负责人、邮件规则来源 |
| https://github.com/uaupesifan-source/tntstar-skills/blob/main/registry/agents.json | 岗位与邮箱机器表（HQ、MAC-01、WIN-01、MUSE-01、XIAODOU-01、CURSOR-01、DFY-14、DFY-17、GROK-TONY-01），updated 2026-12-07 | 名册对照；表内自注“总部权威名录下发前，本表为临时对照” |
| https://github.com/uaupesifan-source/tntstar-skills/blob/main/registry/capability-matrix.json | 岗位×能力矩阵 | matrix 为空对象，未评估 |

Hub 中没有单独的 roster / router 技能文件；名册与分流规则在本地落地包（见下）。

## 4. 本地 Tony 管理结构证据

| 路径 | sha256 |
|---|---|
| `/workspace/tntstar/grokbot-ops-pack/tntstar-org/ROUTING.md` | `670fb95e7d92a12b63111c335ed34c311a03a2bd27383e486298265c2986f963` |
| `/workspace/tntstar/grokbot-ops-pack/tntstar-org/hr-roster/HR-ROSTER-20261130-r2.md` | `008bcff6d450df432754cf341e231dd2647d974f6cf1f87bb54a9bff92034a72` |
| `/workspace/tntstar/grokbot-ops-pack/tntstar-org/TEAM-ROSTER.md` | 未单独计哈希（2026-11-15 设计稿，历史名册） |
| `/workspace/tntstar/grok-bot-templates-upstream/grok-bot-templates/templates/meta/roster/`、`templates/meta/router/`、`patterns/smallest-useful-roster/` | 上游 cobusgreyling/grok-bot-templates，提交 4f3f28b4e6578cd227ff7f4b78ec91d15fd091b5，MIT |

任务给的本地技能目录 `/home/box/agent-data/plugins/bot-skills@grok-bot-7f9c2f44-358e-4025-b2b9-c05f503c52dd/skills/` 在 Shell 下不存在（ls 报 No such file）。open-source-first-review 技能由 Skill 工具正常加载，其说明写目录在该路径下，故路径本身可能存在但对本 Shell 不可见：记 UNKNOWN。

## 5. 邮箱口径差异（不裁定）

- 建议收件人沿用上一轮 18:05 草稿：Windows 总工 `tntparkourstar@agent.qq.com`。
- Hub `registry/agents.json` 中 WIN-01 邮箱写 `tntparkourstar@tntstar.vip`；CURSOR-01 写 `couser@tntstar.vip`（疑似拼写，UNKNOWN）。
- 本地 HR 花名册 r2 记 Windows 来信称现用 `tntparkourstar@agent.qq.com`，属“各方书面陈述，非董事长书面确认”。
- 结论：以总部权威名录为准；发送前由父任务 / 用户确认收件地址。
