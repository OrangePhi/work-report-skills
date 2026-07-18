# work-report-skills

**大白话口述 → 日 / 周 / 月 / 季 / 年报五级自动整理归档的 Claude Code skills。**

> Dictate your day in plain words — get structured daily/weekly/monthly/quarterly/annual reports, neatly archived.

不挖 git 记录、不读 AI 会话历史。你每天用大白话说一句"今天干了啥"，它整理成结构化日报归档；周末一句"整理周报"，它汇总本周日报；月、季、年同理，逐级聚合，最后直接拿去汇报/述职。

## 特点

- **口述即归档**：说人话就行，自动转书面语、按板块归类（完成/进行中/风险/计划）
- **追问式回忆**：记日报时先基于上一份日报的"进行中/明日计划"追问 3-5 个问题，帮你找回白天忘掉的细节（适合内网办公、只能晚上回家整理的场景）；答"忘了"或"直接写"即可跳过
- **五级级联**：日报 → 周报 → 月报 → 季报 → 年报，每级只汇总下一级，信息不失真
- **自动归档**：`年/季度/月/周` 目录结构自动创建，每天一个文件，命名统一
- **正式汇报体**：周报及以上可直接提交——结论优先、三段式（做了什么→产出→下一步）、按主线聚合不写流水账
- **不杜撰**：所有内容可追溯到你的口述，没说的绝不编
- **零依赖**：纯 SKILL.md 提示词，无需 Node / Python

## 目录结构

```
~/work-reports/                      ← 可配置（WORK_REPORT_ROOT）
└── 2026/
    ├── Q3/
    │   ├── 07月/
    │   │   ├── W29_07.13-07.19/
    │   │   │   ├── 2026-07-17_周五.md     ← 日报，每天一个
    │   │   │   └── 2026-W29_周报.md
    │   │   └── 2026-07_月报.md
    │   └── 2026-Q3_季报.md
    └── 2026_年报.md
```

跨月的周按 **周四所在月份** 归属整周（ISO 惯例），保证每周的日报完整地待在同一个文件夹，逐级汇总永不切碎。

## 安装

```bash
git clone https://github.com/OrangePhi/work-report-skills.git
cp -r work-report-skills/skills/* ~/.claude/skills/
```

Windows 上第二步等价于把 `skills\` 下的 5 个文件夹复制到 `C:\Users\<你>\.claude\skills\`。

## 配置归档目录（可选）

默认归档到 `~/work-reports`。想改位置，在 `~/.claude/settings.json` 中加：

```json
{
  "env": {
    "WORK_REPORT_ROOT": "D:/my-reports"
  }
}
```

## 用法

在 Claude Code 里直接说：

| 想干什么 | 怎么说 |
|---------|--------|
| 记日报 | 大白话："今天开了xx评审会，把xx模块写完了，还修了个bug……" |
| 补日报 | "补一下昨天的日报：……" |
| 出周报 | "整理周报" / "出上周周报" |
| 出月报 | "整理月报" |
| 出季报 | "整理季报" / "Q3 总结" |
| 出年报 | "整理年报" / "年度总结" |

当天多次口述会自动合并进同一份日报；下级报告缺失时（如某周没写周报），上级汇总会临时补算并提醒你。

## 环境要求

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)
- GNU date：Windows（git bash）/ Linux 自带；macOS 可 `brew install coreutils` 使用 `gdate`，或直接由 Claude 推算日期（skill 内已注明规则）

## 致谢

写作原则（结论优先、三段式、按主线聚合、不杜撰）借鉴了 [weekly-report-skill](https://github.com/longzhengwu-web/weekly-report-skill) 的理念；选型阶段亦参考了 [daily-report-skill](https://github.com/umlink/daily-report-skill)、[claude-daily](https://github.com/mariano-aguero/claude-daily) 等同类项目，本项目走"口述输入"路线与它们互补。

## License

[MIT](LICENSE)
