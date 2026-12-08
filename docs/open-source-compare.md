# 开源对照：分支部门负责人 / 多智能体团队管理

- 时间：2026-12-08 18:20 北京时间（Asia/Shanghai）
- 流程：按 open-source-first-review 第一步先查开源成熟方案，再对照 TNTSTAR 现状。只做网页 / API 只读检索，未安装、未克隆外部代码。
- 星数与许可取自 2026-12-08 18:17 左右 GitHub API 返回；未逐条核对提交历史细节。

## 对照表

| # | 项目 | 链接 | 许可 | 星数 | 可借鉴点 | 标签 |
|---|---|---|---|---|---|---|
| 1 | Paperclip（Paperclip Labs） | https://github.com/paperclipai/paperclip ；文档 https://docs.paperclip.ing/guides/org/org-structure/ | MIT | 120,351 | 严格树状组织：每个智能体只汇报给一个上级；管理者把目标拆成子任务分给下属；阻塞向上升级；任务有“负责人 → 审查人 → 批准人”分级，完成先交审查人而不是直接关闭；审批留给人 | **需小改**：规则可直接借鉴（单一上级、唯一负责人、审查与执行分开、人拍板），但平台本身要部署服务，不建议分支安装 |
| 2 | cobusgreyling/grok-bot-templates | https://github.com/cobusgreyling/grok-bot-templates ；本地副本 `/workspace/tntstar/grok-bot-templates-upstream/grok-bot-templates/` | MIT | 164 | templates/meta/roster（名册教练：先清点、先合并再扩充、起始团队最多 4 岗）；templates/meta/router（分流官：选唯一负责岗、写交接、保持安静）；patterns/smallest-useful-roster | **可直接用**：Tony 团队的名册教练、分流官本来就改编自此模板（本地 UPSTREAM-PROVENANCE 记提交 4f3f28b），分支负责人照本地中文合同用即可 |
| 3 | Orgtree（Maurdekye） | https://github.com/Maurdekye/orgtree | MIT | 235 | 画布式上下级树；管理者的“团队章程”向下适用于其全部下属；每个智能体权限与可用工具单独设定 | **需小改**：只借“上级章程向下适用”的思路；是桌面应用，要装到本机，不建议分支安装 |
| — | Swarms HierarchicalSwarm（kyegomez） | https://github.com/kyegomez/swarms | 未核 | 未核 | 指挥者拆计划、分给工人、多轮复核 | **不建议用**：Python 编排框架，需要写代码和跑模型，和“分支负责人管团队”的管理流程不是一类 |

## 与 TNTSTAR 现状对照

| 开源做法 | TNTSTAR 已有 | 差异 |
|---|---|---|
| 单一上级、树状汇报 | ROUTING.md：每项工作只有一个负责岗位；Hub registry/agents.json 有 reports_to 字段 | 一致 |
| 完成先交审查人 | ROUTING.md 第 5 条：执行者不得自我核验；产出、审查、独立核验是不同岗位 | 一致，本包写为“不自审自过” |
| 审批留给人 | 董事长拍板；外发邮件由人在发送卡点发送 | 一致 |
| 先合并再扩充 | 名册教练：提合并建议，不创建、不裁撤；HQ AMENDMENT-02 | 一致 |
| 管理者章程向下适用 | Hub `skills/branch-bot-dept-mgmt.md` 定位 + 本包 SKILL.md | 本包补操作步骤 |

## 多角度建议

- 能否变成可复用技能：能。本包 `SKILL.md` 与 `local-skill-body.md` 已按可复用技能写法整理（使用时机、步骤、排除、验收）。
- 部门协作 / 仓库组织：建议由 DFY-17 把 `skills/branch-bot-dept-mgmt.md` 补登 CATALOG 与 registry/skills-catalog.json（补署名头），本包作为其“操作细则”附在同目录或 `skills/governance/`；是否入库由 DFY-17 / 总部定，本包不推仓。
- 总标签：**需小改**（Hub 定位文件未登记 CATALOG、无署名头；本包为 L1 草案，未经审定）。
