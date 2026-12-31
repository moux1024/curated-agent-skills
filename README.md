# Curated Agent Skills（与本地会话内容相关）

整理自 https://github.com/topics/agent-skills（2026-12-22），筛选标准：与本地工作流相关——儿童计算机架构教育游戏（Unity3D）开发、中文长文写作、小红书/推广内容、可视化图解、跨会话改进。

## 开发工程（与 Unity3D 教育游戏开发相关）

| 仓库 | Stars | 更新 | 说明 |
|------|-------|------|------|
| [morluto/rea](https://github.com/morluto/rea) | 517.2k | 2026-12-30 用 agent 逆向工程任何东西（应用行为到原生二进制）— 2026-11-06 新增，可为"理解模块行为"教学设计提供参照 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 222.7k | 2026-12-14 让 agent 像"最懒的资深工程师"一样思考：能不写的代码就不写（YAGNI），适合克制地推进游戏原型 |
| [garrytan/gstack](https://github.com/garrytan/gstack) | 146.6k | 2026-12-30 让 agent 写的代码可信：审查、QA、破坏性命令防护、自带证据的 PR，适配 Claude Code 等编码 agent — 2026-12-02 新进榜并收录 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 127.6k | 2026-12-30 生产级工程 skill 集，覆盖编码 agent 的核心开发流程 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62.4k | 2026-12-30 确定性流水线 + LLM Agent 的混合代码审查，内置多语言规则集（NPE/线程安全/XSS/SQL注入）— 2026-11-05 新增 |

## 写作与去模板化

| 仓库 | Stars | 更新 | 说明 |
|------|-------|------|------|
| [blader/humanizer](https://github.com/blader/humanizer) | 86.1k | 2026-12-30 去除 AI 生成痕迹的写作 skill。本地已有其中文定制版 `humanizer-zh`（v4.0.0 及 11-19 提交已于 2026-11-22 同步至本地 v2.2.0，2026-12-14 同步上游 4.1.0 §8 数字范围连接号例外与 5.0.0 改写稿复查规则至本地 v2.3.0；12-19 上游 5.0.1/5.0.2 经 diff 核实为纯措辞润色与示例替换，无规则级变化；12-28 提交经核实仅为打包校验工具与插件元数据修复；12-30 提交（PR #415）经 files API 核实仅为 §规则 Before 示例行措辞修正（+1/-1），规则文本无变化。SKILL.md 仍为 5.0.2，无规则级变化，无需重同步），仅作上游参考 |

## 营销与内容增长

| 仓库 | Stars | 更新 | 说明 |
|------|-------|------|------|
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 69.9k | 2026-12-29 CRO、文案、SEO、增长工程，与小红书推广工作流相关 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 89.0k | 2026-12-30 跨 Reddit/X/YouTube/HN/Polymarket 及全网调研任一主题并合成有依据的综述 — 2026-11-23 新增，可用于推广选题与热点调研 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 117.1k | 2026-12-31 开源 AI 视频编辑器：写 HTML 渲染 MP4，可用 Claude Code/Codex 驱动（HeyGen 出品）— 2026-11-23 新进榜并收录，可作游戏宣传视频制作参照 |

## 设计与反 AI slop

| 仓库 | Stars | 更新 | 说明 |
|------|-------|------|------|
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 135.5k | 2026-12-28 给编码 agent 设计品味：艺术方向、参考图、浏览器检查 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 114.2k | 2026-12-30 协作式 AI 设计 agent 工作区（本地优先），可为游戏 UI/原型设计提供参照 — 2026-11-06 新增（注：工作区应用，非 skill） |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 134.0k | 2026-12-29 设计词汇表，polish/critique/audit，拦截 AI slop |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 69.4k | 2026-12-28 面向设计师与工程师的 skill 集（Vaul/Sonner 作者出品）— 2026-11-12 新增，与游戏 UI 设计工作流相关 |

## 可视化与图解（与游戏架构讲解图相关）

| 仓库 | Stars | 更新 | 说明 |
|------|-------|------|------|
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 115.9k | 2026-12-30 把想法/计划/代码库变成交互式图表——与"计算机架构教育"的图解需求直接相关 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 84.9k | 2026-12-30 编辑级图表设计，54 种图型，自包含 HTML+SVG |

## 跨会话自我改进与知识沉淀

| 仓库 | Stars | 更新 | 说明 |
|------|-------|------|------|
| [pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent) | 807 | 2026-10-22 跨会话沉淀 learnings/errors/corrections，持续优化历史会话效果。**已安装到本地 v4.0.5；2026-12-31 复查上游无更新（Stars 807）** |
| [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | 41.6k | 2026-12-28 蒸馏任何人的思维方式（心智模型、决策启发式、表达DNA）— 2026-11-09 新增，与"专家构建/会话沉淀"工作流相关 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41.4k | 2026-12-28 把技术书 PDF 转成可用的 agent skill — 2026-11-09 新增，可作"教育内容→skill"转化参照 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 34.3k | 2026-12-30 | 开源 AI 记忆平台，给 agent 持久长期记忆 — 2026-11-09 新增（注：平台/库，非 skill，暂仅收录不安装；2026-11-23 跌出 top-30） |

## 综合索引

| 仓库 | Stars | 更新 | 说明 |
|------|-------|------|------|
| [anthropics/skills](https://github.com/anthropics/skills) | 213.8k | 2026-12-22 Anthropic 官方 Agent Skills 仓库（最新提交 12-22 为 claude-api skill 更新：Opus/Sonnet 5.6 模型信息与 async tools/SDK 指南，非新 skill） |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 61.1k | 2026-12-31 Claude Code 优质资源精选（skills/plugins/工具）— 2026-11-05 新增 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82.5k | 2026-12-30 Claude Skills 精选列表 |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 54.5k | 2026-12-21 5,400+ 已筛选分类的 OpenClaw skill 索引 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 56.0k | 2026-12-30 3,000+ 可复用 agent skill，含本地目录发现与计划预览 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44.3k | 2026-12-28 一份 Markdown 适配多工具的 plugins/agents/skills/commands 集合 — 2026-11-09 新增 |
| [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) | 38.7k | 2026-12-27 1000+ 来自官方团队与社区的 agent skill 精选 — 2026-11-09 新增（2026-12-14 核实：原仓库 VoltAgent/awesome-agent-skills 已改名 VoltAgent/claude-code-skills，Stars 38.1k 一致） |

### 浏览后过滤未收录

- paperclipai/paperclip（125.7k，工作 agent 管理应用）、CherryHQ/cherry-studio（55.0k，模型工作区应用）：均非 skill（nexu-io/open-design 收录但注明非 skill）
- career-ops-hq/career-ops（91.8k，求职 agent）、reactive-resume/reactive-resume（47.1k，简历工具）、K-Dense-AI/scientific-agent-skills（62.2k，科学技能库）：与本地工作流无关
- github/awesome-copilot（42.6k，Copilot 专用）、davila7/claude-code-templates（35.3k，组件注册表，**2026-12-02 被 garrytan/gstack 挤出 top-30**）、alirezarezvani/claude-skills（2026-11-12 跌出 top-30，大而全合集）、googleworkspace/cli（33.0k，Google Workspace CLI）：与本地工作流匹配度低 — 2026-11-09 补充
- topoteretes/cognee：2026-11-23 跌出 top-30（跨会话类目保留条目并注明）

---
*由 WorkBuddy 自动化整理生成，数据截取自 2026-12-31 的 GitHub 话题页。*

## 已基于本清单反向优化自建 skill（2026-11-02）

| 自建 skill | 参照来源 | 改动 |
|------------|---------|------|
| humanizer-zh v2.2.0 | blader/humanizer v4.0.0 + 11-19 提交 | 2026-11-22 同步：非正式文本不过度编辑规则、"部分"指代与"总的来说"收尾信号、允许补充确认为真的细节、交付核对项相应放宽 |
| longform v0.1.1 | anthropics/skills 官方规范 | 修复死指针（xhs-replica）、专家包引用加降级说明、description 触发推力 |
| xhs-story v1.1.1 | marketingskills/copywriting | Step 5 注入三问门（画面化/可证伪/竞品换位）、punch 配给、[NEED] 缺料标记（2026-11-06 已按不活跃规则移入废纸篓） |
| promo-atlas v1.0.2 | marketingskills/copywriting | copy-voice.md 新增换位测试与 punch 配额，接入交付前六问 |
| novel-atlas v0.5.0 | — | 2026-11-09 按一周未活跃规则移入废纸篓；2026-11-12 经用户裁决恢复（~/.workbuddy/skills/novel-atlas 完整还原 v0.5.0） |

## Skill 审查记录
- 2026-12-31：topic 页扫描（search API，per_page=30）仓库集合与 12-30 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 517.2k、ponytail 222.7k、anthropics/skills 213.8k、gstack 146.6k、taste-skill 135.5k、impeccable 破 134.0k、hyperframes 117.1k、archify 115.9k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 807）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交仍 12-22（claude-api skill 更新，非新 skill）；blader/humanizer 12-30 有新提交（PR #415），经 files API 核实仅为 §规则 Before 示例行措辞修正（+1/-1），规则文本无变化，SKILL.md 仍为 5.0.2，本地 v2.3.0 无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 7 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-30：topic 页扫描（search API，per_page=30）仓库集合与 12-29 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 515.6k、ponytail 221.9k、anthropics/skills 213.5k、gstack 146.4k、taste-skill 135.0k、impeccable 133.0k、hyperframes 116.4k、archify 115.4k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 807）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交仍 12-22（claude-api skill 更新，非新 skill）；blader/humanizer 最新提交仍 12-28（12-29 已核实为打包校验工具替换与插件元数据修复，SKILL.md 最后修改仍为 12-19，v5.0.2，无规则级变化），本地 v2.3.0 无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 7 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-29：topic 页扫描（search API，per_page=30）仓库集合与 12-28 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 514.2k、ponytail 221.2k、anthropics/skills 213.2k、gstack 146.2k、taste-skill 134.6k、impeccable 132.2k、hyperframes 115.7k、archify 115.0k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 806）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交仍 12-22（claude-api skill 更新，非新 skill）；blader/humanizer 12-28 有新提交，经 commits API 核实为打包校验工具替换与插件元数据修复（PR #414/#383/#400），SKILL.md 最后修改仍为 12-19（v5.0.2），无规则级变化，本地 v2.3.0 无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 8 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-28：topic 页扫描（search API，per_page=30）仓库集合与 12-27 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 512.8k、ponytail 220.6k、anthropics/skills 212.8k、gstack 146.1k、taste-skill 134.3k、impeccable 131.7k、hyperframes 115.1k、archify 114.7k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 807）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交仍 12-22（claude-api skill 更新，非新 skill）；blader/humanizer 最新提交仍 12-19（v5.0.2，无新 commit/release，无规则级变化），本地 v2.3.0 无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 8 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-27：topic 页扫描（search API，per_page=30）仓库集合与 12-26 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 512.3k、ponytail 220.4k、anthropics/skills 212.7k、gstack 146.0k、taste-skill 134.1k、impeccable 131.5k、hyperframes/archify 114.8k/114.5k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 807）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交仍 12-22（claude-api skill 更新，非新 skill）；blader/humanizer 最新提交仍 12-19（v5.0.2，无新 commit/release，无规则级变化），本地 v2.3.0 无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 8 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-26：topic 页扫描（search API，per_page=30）仓库集合与 12-25 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 510.8k、ponytail 219.7k、anthropics/skills 212.2k、gstack 145.8k、taste-skill 133.6k、impeccable 130.9k、hyperframes 113.9k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 807）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交仍 12-22（claude-api skill 更新，非新 skill）；blader/humanizer pushed_at 显示 12-24 但最新实际提交仍为 12-19（v5.0.2，无新 commit/release，无规则级变化），本地 v2.3.0 无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 8 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。
- 2026-12-25：topic 页扫描（search API，per_page=30）仓库集合与 12-24 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 509.9k、ponytail 219.3k、anthropics/skills 211.9k、gstack 145.7k、taste-skill 133.3k、impeccable 130.6k、hyperframes 113.4k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 807）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交仍 12-22（claude-api skill 更新，非新 skill），skill 清单仍 19 个，无会话记忆类新 skill；blader/humanizer 最新提交仍 12-19（5.0.1/5.0.2 已核实为纯措辞润色，本地 v2.3.0 已覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 8 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-24：topic 页扫描（search API，per_page=30）仓库集合与 12-23 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 508.9k、ponytail 218.8k、anthropics/skills 211.3k、gstack 145.6k、taste-skill 132.9k、impeccable 130.2k、hyperframes 112.9k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 807）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交 12-22（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-19（5.0.1/5.0.2 已核实为纯措辞润色，本地 v2.3.0 已覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档读取权限 deny 规则持续存在（不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；其余 8 个为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。
- 2026-12-23：topic 页扫描（search API，per_page=30）仓库集合与 12-22 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 507.9k、ponytail 218.3k、anthropics/skills 210.9k、gstack 145.4k、taste-skill 132.5k、impeccable 129.7k、hyperframes 112.2k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 806）、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新实际提交 12-22（claude-api skill 更新：Opus/Sonnet 5.6 模型信息与 async tools/SDK 指南，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-19（5.0.1/5.0.2 已核实为纯措辞润色，本地 v2.3.0 已覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 48 次被权限拒绝（deny 规则持续存在，不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-22：topic 页扫描（search API，per_page=30）仓库集合与 12-21 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 506.8k、ponytail 217.8k、anthropics/skills 210.6k、gstack 145.3k、taste-skill 132.1k、impeccable 129.3k、hyperframes 111.6k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 805）、无 release，本地 v4.0.5 即上游最新；anthropics/skills pushed_at 显示 12-17 但最新实际提交仍为 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-19（5.0.1/5.0.2 已核实为纯措辞润色，本地 v2.3.0 已覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 47 次被权限拒绝（deny 规则持续存在，不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-21：topic 页扫描（search API，per_page=30）仓库集合与 12-20 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 505.7k、ponytail 217.2k、anthropics/skills 210.2k、gstack 145.1k、taste-skill 131.7k、impeccable 128.9k、hyperframes 111.0k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 804）、无 release，本地 v4.0.5 即上游最新；anthropics/skills pushed_at 显示 12-17 但最新实际提交仍为 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-19（5.0.1/5.0.2 已核实为纯措辞润色，本地 v2.3.0 已覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 46 次被权限拒绝（deny 规则持续存在，不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-20：topic 页扫描（search API，per_page=30）仓库集合与 12-19 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 504.9k、ponytail 216.7k、anthropics/skills 209.9k、gstack 145.0k、taste-skill 131.4k、impeccable 128.6k、hyperframes 110.6k 等）。上游复查：self-improving-agent pushed_at 仍 10-22（Stars 804）、无 release，本地 v4.0.5 即上游最新；anthropics/skills pushed_at 显示 12-17 但最新实际提交仍为 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 12-19 发布 5.0.1/5.0.2，经 compare diff 核实为纯措辞润色（收紧 SKILL.md 自身行文、替换 Before/After 示例与 hero 图）与插件元数据更新，无规则级变化，本地 v2.3.0 无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 45 次被权限拒绝（deny 规则持续存在，不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-19：topic 页扫描（search API，per_page=30）仓库集合与 12-18 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 504.0k、ponytail 216.0k、anthropics/skills 209.5k、gstack 144.9k、taste-skill 131.0k、impeccable 128.2k、hyperframes 110.1k 等）。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 805、无 release，本地 v4.0.5 即上游最新；anthropics/skills pushed_at 显示 12-17 但最新实际提交仍为 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-13（本地 v2.3.0 已于 12-14 覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 44 次被权限拒绝（deny 规则持续存在，不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-18：topic 页扫描（search API，per_page=30）仓库集合与 12-17 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 502.9k、ponytail 215.4k、anthropics/skills 209.1k、gstack 144.7k、taste-skill 130.4k、impeccable 127.8k、hyperframes 109.6k 等）。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 805、无 release，本地 v4.0.5 即上游最新；anthropics/skills pushed_at 显示 12-17 但最新实际提交仍为 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-13（本地 v2.3.0 已于 12-14 覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 43 次被权限拒绝（deny 规则持续存在，不再重试），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。
- 2026-12-17：topic 页扫描（search API，per_page=30）仓库集合与 12-16 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（**rea 破 501.8k**、ponytail 214.7k、anthropics/skills 208.7k、gstack 144.4k、taste-skill 130.0k、impeccable 127.4k、hyperframes 108.6k 等）。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 805、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新提交仍 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-13（本地 v2.3.0 已于 12-14 覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 42 次被权限拒绝（deny 规则拦截），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。
- 2026-12-16：topic 页扫描（search API，per_page=30）仓库集合与 12-15 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（**rea 破 500.6k**、ponytail 213.9k、anthropics/skills 208.4k、gstack 144.2k、taste-skill 129.7k、impeccable 126.9k、hyperframes 106.7k 等）。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 805、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新提交仍 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-13（本地 v2.3.0 已于 12-14 覆盖），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 41 次被权限拒绝（deny 规则拦截），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-15：topic 页扫描（search API，per_page=30）仓库集合与 12-14 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 破 499.6k、ponytail 213.2k、anthropics/skills 208.1k、gstack 144.0k、taste-skill 129.3k、impeccable 126.6k、hyperframes 104.2k 等）。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 805、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新提交仍 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 12-13（本地 v2.3.0 已于 12-14 覆盖上游 4.1.0/5.0.0 同步点），无需重同步。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 40 次被权限拒绝（deny 规则拦截），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-14：topic 页扫描（search API，per_page=30）仓库集合与 12-13 基本一致，唯一变化：**VoltAgent/awesome-agent-skills 已改名为 VoltAgent/claude-code-skills**（经 API 重定向核实，Stars 38.1k 不变），清单条目已同步改名并注明。Stars/日期全量刷新（rea 498.6k、ponytail 212.2k、anthropics/skills 207.8k、gstack 143.9k、taste-skill 129.0k、impeccable 126.2k 等）。**humanizer-zh 增量同步 v2.2.0 → v2.3.0**：上游 12-13 发布 4.1.0（§8 数字范围连接号例外——20–25 °C、pp. 12–18 等既有记法的连接号不算破折号命中）与 5.0.0（改写稿本身复查规则——分阶段残句/形状重复段落/泛化反应）；5.0.0 其余变化（粘贴文本只返回改写稿、GH CLI 发现性、Codex marketplace、English-only 声明）为输出行为或安装元数据，本地已覆盖或不适用于中文版。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 805、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新提交仍 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill。topic 页本次无会话记忆/跨会话改进类新 skill，无新装。skill 审查：会话存档第 39 次被权限拒绝（deny 规则 Read 拦截 Grep 工具），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。**无更好替代品情形；无删除项**。

- 2026-12-13：topic 页扫描（search API，per_page=30）仓库集合与 12-12 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 497.5k、ponytail 210.6k、anthropics/skills 207.4k、gstack 143.8k、taste-skill 128.7k、impeccable 125.8k 等）。会话存档读取第 38 次被权限拒绝（deny 规则拦截 Grep 工具），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃，无理由删除；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 802、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新提交仍 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 11-19（本地 v2.2.0 已覆盖该同步点），无需重同步。topic 页本次未出现会话记忆/跨会话改进类新 skill，无新装。**无更好替代品情形；无删除项**。

- 2026-12-12：topic 页扫描（search API，per_page=30）仓库集合与 12-11 完全一致（30 个，无新增/减少），仅刷新 Stars 与日期（rea 496.7k、ponytail 209.4k、anthropics/skills 207.1k、gstack 143.6k、taste-skill 128.4k、impeccable 125.5k 等）。会话存档读取第 37 次被权限拒绝（deny 规则 Bash 拦截），沿用 2026-11-06 真实统计：grill-me 17 次（近7天3）、promo-atlas 4 次（近7天4），两者在最后可核实数据中均活跃，无理由删除；humanizer-zh/longform 受用户级 MEMORY.md 保护；novel-atlas 为用户 11-12 裁决恢复的受保护 skill；self-improving-agent 为自动化工具 skill；mattpocock-skills__skillhub、web-access、open-code-review__skillhub、devbuddy-web-scraper、minitool-zip-builder、redapp-cli、xhs-note-english 为用户主动安装保留；本地 skills 仍为 13 个（promo-atlas.zip 安装包残留仍在）。上游复查：self-improving-agent pushed_at 仍 10-22、Stars 802、无 release，本地 v4.0.5 即上游最新；anthropics/skills 最新提交仍 12-04（claude-api skill 更新，非新 skill），无会话记忆类新 skill；blader/humanizer 最新提交仍 11-19（本地 v2.2.0 已覆盖该同步点），无需重同步。topic 页本次未出现会话记忆/跨会话改进类新 skill，无新装。**无更好替代品情形；无删除项**。

