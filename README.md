<div align="center">

<img src="./assets/hero-banner.jpg" alt="NJUPT AirMail — PAR AVION · FROM XIANLIN TO THE WORLD" width="100%" />

# ✉️ NJUPT AirMail · 南邮航空信

**PAR AVION · 从仙林与三牌楼寄往全世界的开源升学与求职飞跃指南**

*面向南京邮电大学（NJUPT）同学的 **转专业 · 留学飞跃 · 保研考研 · 职业求职** 全链路实战知识库 & AI Agent Skill*

[![PAR AVION](https://img.shields.io/badge/PAR_AVION-NJUPT_AirMail-005BAC?style=for-the-badge&logo=paper-plane&logoColor=white)](https://github.com/sengo0723/njupt-flying-guide)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md_Ready-E63946?style=for-the-badge)](./SKILL.md)
[![Modules](https://img.shields.io/badge/Modules-10_Stamps_·_8_Regions-F4B942?style=for-the-badge&labelColor=1D2D44)](./references/)
[![Updated](https://img.shields.io/badge/Data_Window-2024--2026-2A9D8F?style=for-the-badge)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-1D2D44?style=for-the-badge)](./LICENSE)

[拆开信封](#-信封里装了什么10-枚航空邮票) · [航线导航](#-全链路起飞导航图) · [避坑红线](#-起飞前安检8-条南邮必看红线) · [装进 AI Agent](#-把航空信装进你的-ai-agent) · [投递明信片](#-向航空信箱投递新明信片)

</div>

---

## 📮 为什么叫「南邮航空信」？

南邮天生带着一个**“邮”**字。曾经的**航空信（AirMail / Par Avion）**，红蓝斜纹信封一封，漂洋过海传递坐标与讯息；今天，这封开源航空信写给每一位站在本科或研究生分叉路口的**小柚子**——

不管你的下一站是：
- 🔄 **大一大二转专业**：2026“转出放开 + 转入卡 15% + 7 院笔试斩杀线”新趋势、各热门院系笔机面试真题、13 门平台课免跑章替代与平转/编级裁决；
- ✈️ **跨洋飞跃**：美 / 港 / 新 / 英 / 澳 / 加 / 欧 / 日 硕博申请，查南邮真实 Bar、List、匿名 DP 与签证风控；
- 🎓 **国内保研与考研**：对照南邮最新修订规章（`校发〔2025〕7号`）、本硕博贯通/研支团、2026 985 向下挤压实况与读研选导卡盲审红线；
- 💼 **职场起飞**：看清互联网 AI、华为/海思/荣耀、通信芯片/电源/嵌入式、三大运营商及海外本地求职的 2026 最新行情与薪资祛魅；

这里没有空泛的焦虑鸡汤，只有**贴合南邮校情的实操坐标**——既能当 Markdown 手册直接翻阅，也能一键装载为 **AI Agent Skill**（兼容 **Antigravity / Codex / Claude Code / Cursor**），按需调用，不塞爆上下文。

<div align="center">
  <img src="./assets/launchpad-desk.jpg" alt="NJUPT AirMail Launchpad Desk — Study Abroad, Baoyan, and Tech Career" width="88%" />
</div>

---

## 🧭 全链路起飞导航图

不知道先拆哪一封？按你当前所处的阶段顺着航线走：

```mermaid
flowchart LR
    Start(["🍊 刚拿到南邮学生卡 / 准备规划"]) --> Q{"你当前的核心目标？"}

    Q -->|"🔄 大一大二转专业"| T1["10 转专业全攻略 · 考核/替换/避坑"]
    T1 --> A1

    Q -->|"✈️ 跨洋留学"| A1["01 校内教务 · 重修 · 均分 · WES"]
    A1 --> A2["02 历届匿名 DP & 03 地区 Bar / List"]
    A2 --> A3["04 标化/软背景 & 05 DIY/避坑"]
    A3 --> A4["06 美加签证/背调 & 预算换汇"]

    Q -->|"🎓 保研 / 考研 / 双线"| B1["09 保研官方规则 · 考研 · 选导红线"]
    B1 --> B2{"首考制 vs 重修刷分<br/>签字前最终抉择"}
    B2 -->|"放弃保研出国"| A1
    B2 -->|"锁定国内读研"| C1

    Q -->|"💼 就业 / 读研ROI评估"| C1["08 多行业求职行情 · 薪资祛魅 · 判官裁决"]

    Dict["07 黑话 · 院校昵称 · 状态暗语词典"] -.->|"随时查词消歧"| A2
```

---

## 🗂️ 信封里装了什么？（10 枚航空邮票）

> 项目采用 **Progressive Disclosure（渐进式按需加载）** 架构：`SKILL.md` 作为总控台，10 份专题手册按需展开，内置 `🟢 长期稳定` / `🟡 年度迭代` / `🔴 高动态风控` 三级时效标记，并对社区高频争议均配有**「判官裁决」**。

| 邮票编号 | 专题手册 | 核心内容速览 | 时效分级 |
| :---: | :--- | :--- | :---: |
| **01** | [**校内教务、GPA、重修与材料**](references/01_njupt_admin_gpa_retake.md) | 2025 院系调整（AI 院独立/双学位/二学历避坑）、C 语言机考/课程改版、均分证明、重修与 WES | `🟢/🟡` |
| **02** | [**南邮匿名 DP 案例库（2023–2027 Fall）**](references/02_njupt_dp_database.md) | 覆盖美 / 港 / 新 / 英 / 澳 / 加 / 欧 / 日 8 大地区历届匿名录取与拒信三维基准 | `🟡` |
| **03** | [**各地区真实 Bar、List 与口碑**](references/03_regional_bar_and_lists.md) | 港三新二志愿顺位、英国南邮 List 档位、美硕梯度、澳加欧日性价比与就读踩坑 | `🟡` |
| **04** | [**标化考试与软背景指南**](references/04_tests_and_soft_bg.md) | 南京雅思/GRE/JLPT 考点设备实测、科研/OSPP/GSoC/实习优先级、远离水 EI 与付费科研 | `🟢/🟡` |
| **05** | [**中介避坑、DIY 与港校面经**](references/05_agency_blacklist_and_diy.md) | 中介常见套路拆解、DIY 时间线与文书去 AI 味、CUHK/PolyU 网申状态查法、HKU/港中深笔面试真题 | `🟢/🟡` |
| **06** | [**签证风控、预算与换汇防骗**](references/06_visa_budget_career.md) | 2025–2026 美签审查（10043 概念澄清/Check/个案）与加签安调、各国真实学费租房成本、换汇防冻卡红线 | `🔴` |
| **07** | [**黑话、院校昵称与暗语词典**](references/07_glossary_nicknames_and_slang.md) | 南邮校内简称、海外院校昵称、重名缩写消歧、网申暗语及华为/运营商/转专业高频黑话 | `🟢` |
| **08** | [**多行业就业行情与薪资祛魅**](references/08_career_industries_and_job_hunting.md) | 2026 华为/荣耀/字节/运营商/芯片/电源/嵌入式/海外求职最新行情、工程底线与 5 大争议裁决 | `🔴` |
| **09** | [**保研官方规则、考研与选导红线**](references/09_baoyan_and_path_tradeoffs.md) | 核实至 `校发〔2025〕7号`：首考制/六级门槛、本硕博/研支团、考研选导卡盲审红线与双线博弈 | `🟡` |
| **10** | [**南邮转专业全攻略与过渡避坑**](references/10_major_transfer_guide.md) | 2026 转出放开/转入卡 15% 新政、各院笔机面试真题、13 门免跑章替换、转任选/免修与 5 大争议裁决 | `🟡` |

---

## 🚨 起飞前安检：8 条南邮必看红线

在翻开任何攻略前，先把这 8 条最容易让人白干一年的红线刻在心里：

1. **算术均分证明已停开（2025 秋起，校友多次实地确认）**：教务处仅出加权绩点版，不再为自拟算术均分盖章（刷全校任选课拉算术均分意义大减，但任选课仍计入 WES）。
2. **保研执行「首考制」且与出国不可兼得**：`校发〔2025〕7号` 已全校统一按**首考绩点**算推免智育排名，且常规通道硬卡**本校六级 425+**；按《本科学生办理成绩单的暂行规定》，保研学生原则上在研究生毕业前不允许办理出国成绩单——**决定出国必须在签字前书面放弃保研**。
3. **美加签证风险（分清官方与个案）**：10043 没有官方高校名单，南邮目前不在美国实体清单上；但有美校因自身筛查政策对南邮 PhD 录取者不给 funding 的个案，美签 Check、加签安调也常见——**录取后问清 funding 政策、预留签证时间；DS-160 按 I-20 专业名填写并如实回答所有问题**。
4. **NTU EEE 志愿顺位坑（校友经验）**：第一志愿出结果前后续志愿常不推进且默拒常见——**第一志愿放最想去且把握较大的项目，别把最卷的项目放第一**。
5. **不建议买付费科研、发水 EI**：3 万左右付费科研对申请提升很有限；付费即录的低质量会议论文对申博可能是负面信号，别指望它加分。
6. **三大高频低级翻车点**：线上成绩单未发邮件点“更新支付状态→重发”绝不截预览图；毕业前开齐在校证明；**严禁私人换汇/C2C/U 卡交学费**（极易涉案冻卡）。
7. **中介与语培清醒原则**：警惕天价打包、合同限单专业、捆绑付费科研与高返佣语培；申澳洲善用免费正规校代。
8. **就业与应届生身份红线**：授课硕申请期 **GPA 权重最大**，求职期 **实习经历权重最大**；**先正式入职交社保再去读 1 年海硕**，不少企业校招不再认应届身份（以各企业招聘公告为准）。

---

## 🤖 把航空信装进你的 AI Agent

本项目遵循开放的 **`SKILL.md`** 规范，安装后你的 AI 助手会自动具备「南邮升学与求职领航员」能力，并在你提问时精准加载对应章节，不会浪费 Token。

- **规则类问题「官方原文优先」防误导机制**：内置强制核验协议——遇到保研/转专业/学籍/海外 DDL/签证等有明确答案的规则类问题，Agent 会**优先联网检索截至当前的最新官方原文**，再结合手册里的实操暗坑与争议判官结论作答，避免仅凭口耳相传产生原则性错误。

### 一键安装

**Antigravity / Codex：**
```bash
git clone https://github.com/sengo0723/njupt-flying-guide.git ~/.agents/skills/njupt-flying-guide
```

<details>
<summary><b>其他 AI 工具安装路径（Cursor / Claude Code）</b></summary>

```bash
# Cursor
git clone https://github.com/sengo0723/njupt-flying-guide.git ~/.cursor/skills/njupt-flying-guide

# Claude Code
git clone https://github.com/sengo0723/njupt-flying-guide.git ~/.claude/skills/njupt-flying-guide
```

</details>

### 装好后可以这样直接问它

> 💬 *“大一想从材料/经管转计软或通工，2026 新政下笔面试怎么准备？转进去后 13 门免跑章课怎么替？”*  
> 💬 *“我是南邮大二通信，如果重修刷高数，对保研和出国分别有什么影响？”*  
> 💬 *“南邮计院均分 86 想申香港和新加坡，CUHK / HKU / NTU / PolyU 怎么定梯度和排志愿？”*  
> 💬 *“2026 年华为 13A 和苏南电信/移动市局怎么选？南邮本科不读研能进哪些赛道？”*  
> 💬 *“手里有保研资格但又想申 27fall 美硕/港硕，时间线和承诺书有什么死线？”*

---

## 📡 时效与免责声明

- **隐私保护**：本项目所有案例均为匿名化脱敏基准，不包含任何个人隐私与联系方式。
- **动态核验**：招生 Bar、院校 List、学费、截止日期、南邮教务与推免细则、各国签证政策及招聘行情均会随年份快速变化。请务必以**目标院校官网**、**南京邮电大学本科生院/研招网最新公告**及**使领馆官方政策**作为最终决策依据。

---

## 💌 向航空信箱投递新明信片（Contributing）

开源飞跃手册的生命力来自一届又一届校友的接力。非常欢迎通过 **Pull Request** 或 **Issue** 向信箱投递最新情报：

- **✈️ 投递匿名 DP**：请注明 `申请季（如 27fall / 28fall）· 专业大类 · 均分/GPA · 语言标化 · 核心软背景 · 录取/拒信结果`；
- **🏛️ 更新校内政策**：南邮最新教务证明流程、推免细则微调、重修与学分政策变动；
- **💼 分享笔面试与求职反馈**：港校/美校笔面试真题、最新秋招实习行情与薪资参考；
- **🚫 投递守则**：请勿包含任何真实姓名、学号、联系方式或未经核实的机构广告。

---

<div align="center">

**愿每一封从南邮寄出的航空信，都能准点抵达理想的彼岸。✉️✈️**

Released under the [MIT License](./LICENSE) · Made for every NJUPTer 🍊

</div>
