# NJUPT Flying Guide（南邮留学飞跃指南）

面向 **南京邮电大学（NJUPT）** 同学的开源 **留学与求职实战知识库 + Agent Skill**。

本项目既可以作为结构化的 **Markdown 飞跃手册** 直接阅读检索，也可以直接安装为 **AI Agent Skill**（兼容 Antigravity / Codex / Claude Code / Cursor 等支持标准 `SKILL.md` 规范的 AI 编程与对话工具），采用渐进式按需加载（Progressive Disclosure）架构，避免一次性撑爆上下文。

---

## 核心特性

- **高度贴合南邮校情**：覆盖成绩单与加权均分证明、三牌楼/仙林盖章实操、重修刷分与跨院替学分、保研与出国冲突红线、WES 换算规律及毕设离校等校内高频实操问题。
- **多地区均衡覆盖**：涵盖 **美国、香港、新加坡、英国、澳洲、加拿大、欧陆与日本** 的历届匿名录取/拒信 DP、院校 List 认定、真实 Bar 与就读口碑。
- **时效分级与迭代机制**：内置 `🟢 长期稳定` / `🟡 年度迭代` / `🔴 高动态风控` 三级时效标记与 **2024 → 2026 关键政策变化对照表**，避免沿用过时信息。
- **留学 + 保研 + 就业全视角**：除海外申请全流程外，单独整理**南邮推免官方规则（核实至校发〔2025〕7号）与保研/出国双线博弈**，以及互联网/AI、华为/荣耀/海思、通信/芯片、金融/运营商与海外本地求职行情和薪资祛魅。
- **黑话与歧义消歧词典**：内置南邮校内简称、海外院校外号、重名缩写消歧（如 `南大` / `UW` / `UA` / `CU`）与网申状态暗语，方便新手与 AI Agent 准确理解语境。

---

## 目录结构

```text
njupt-flying-guide/
├── SKILL.md                                         # Agent Skill 主入口（按需路由 + 8 条核心红线 + 时效协议）
├── README.md                                        # 项目说明文档
├── LICENSE                                          # MIT License
└── references/                                      # 分主题结构化知识库
    ├── 01_njupt_admin_gpa_retake.md                 # 南邮校内实操：教务、GPA/均分、重修、WES 与推荐信
    ├── 02_njupt_dp_database.md                      # 2023–2027 Fall 南邮匿名录取/拒信 DP 案例库
    ├── 03_regional_bar_and_lists.md                 # 各地区院校对南邮的真实 Bar、List 认定与就读口碑
    ├── 04_tests_and_soft_bg.md                      # 标化考试（南京考点实测）与科研/实习/开源软背景指南
    ├── 05_agency_blacklist_and_diy.md               # 中介常见套路避坑、DIY 攻略与港校网申/笔面试真题
    ├── 06_visa_budget_career.md                     # 美加签证/背调风控预警、各国学费租房预算与换汇防骗
    ├── 07_glossary_nicknames_and_slang.md           # 留学圈黑话、院校昵称、重名缩写与状态暗语词典
    ├── 08_career_industries_and_job_hunting.md      # 各行业就业行情、薪资祛魅与海内外求职实战技巧
    └── 09_baoyan_and_path_tradeoffs.md              # 南邮保研（推免）官方规则与保研/出国双线博弈指南
```

---

## 快速使用

### 方式一：安装为 AI Agent Skill（推荐）

将本仓库克隆至你的本地全局 Skills 目录即可（以 Antigravity / Codex 为例）：

```bash
git clone https://github.com/sengo0723/njupt-flying-guide.git ~/.agents/skills/njupt-flying-guide
```

> 若使用 Cursor / Claude Code 等其他客户端，可克隆到对应工具的 `skills/` 目录（例如 `~/.cursor/skills/njupt-flying-guide` 或 `~/.claude/skills/njupt-flying-guide`）。

安装后新开对话，直接向你的 Agent 提问即可自动按需触发，例如：
- *“南邮现在还能开算术均分证明吗？英文成绩单缴费后没发邮箱怎么处理？”*
- *“南邮通信均分 86 想申香港和新加坡，CUHK / HKU / NTU / PolyU 怎么排志愿？”*
- *“南邮大二想重修刷分，哪些规则容易踩坑？”*
- *“南邮申 27fall 美硕/美博有哪些签证和背调风险需要注意？”*

### 方式二：作为飞跃手册直接阅读

直接浏览 `references/` 目录下的 9 篇 Markdown 文档即可按主题查阅。

---

## 时效与免责声明

1. 本项目所有案例均已做匿名脱敏处理，不含任何个人隐私信息。
2. 留学申请 Bar、院校 List、学费、截止日期、校内教务政策及各国签证/移民政策均会随年份动态调整。请务必以**目标院校官网**、**南邮教务处最新通知**及**使领馆官方政策**作为最终决策依据。

---

## 欢迎贡献（Contributing）

欢迎历届南邮同学通过 Pull Request 或 Issue 补充最新申请季（如 27fall / 28fall）的匿名 DP、最新教务/重修政策变更、笔面试真题、学费更新与求职就业反馈：

- 提交 DP 时请注明：**申请季、专业大类、均分/GPA、语言/标化、核心软背景及录取/拒信结果**；
- 请勿包含任何真实姓名、学号、联系方式或未经核实的广告信息。

## License

[MIT](./LICENSE)
