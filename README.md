# 模荐公众号发布 Skill 包

用途：把「已放行公众号图文 → 约定账号发表 → 回传真链/后台状态」做成可复用 skill，方便存档或接到 Cursor / Grok Bot。

## 目录结构

```text
mojian-wechat-publisher-skill/
├── README.md
├── WORKFLOW.md
├── .gitignore
└── .cursor/
    └── skills/
        └── mojian-wechat-publisher/
            └── SKILL.md
```

## 怎么用

1. 把 `.cursor/skills/mojian-wechat-publisher/` 放到项目的 `.cursor/skills/`（或 Grok Bot 对应 skills 目录），按名 `mojian-wechat-publisher` 加载。
2. 只处理**已放行**（或负责人书面点名「这篇发」）的稿；未放行只整理待发。
3. 标题、正文、封面以当轮交接/附件为准，不换仓库旧稿；发表结果以公众号后台「发表记录」为准。
4. 单篇流程与红线见 `WORKFLOW.md` 与 skill 正文。

## 包里不放什么

- 不含成稿、草稿、封面大图、账号凭证或扫码截图
- 不含其他平台（小红书等）发布流程
