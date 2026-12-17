# devpsych-website-ops

> Claude Code Skill —— 《发展心理学》AI 成长学伴网站的运维与迭代流程

把《发展心理学》AI 成长学伴网站（<http://xinlifazhan.cn>）从开发、部署到运维的全套流程固化成一个 Claude Code Skill。

## 这是什么

这不是一个通用模板，而是一段真实 vibe coding 项目（2026-08 ~ 2026-12）的完整复盘：

- **标准工作流**：本地改 → 语法检查 → 本地预览 → 用户确认 → 打包 → OSS 中转 → 部署 → 公网验证 → 记录
- **项目红线**：SSH 不通走 Workbench、上传走 OSS 中转、线上学生数据只增不覆盖、不带 Key 打包…
- **12 类踩坑记录**：SSH reset、上传报服务不可用、`��` 乱码、轮询冲掉 AI 结果、雷达标签被裁、正则写错…
- **Bug 发现与修复**：四种发现途径 + 10 个典型案例 + 修复通用流程

## 目录结构

```
devpsych-website-ops/
├── SKILL.md                  技能主文件（Claude 读取）
├── 功能介绍.md                详细功能介绍（Markdown）
├── 功能介绍.docx              详细功能介绍（Word，排版美化）
├── README.md
├── LICENSE
└── references/
    ├── 架构与文件地图.md      接口 / 数据结构 / 前端要点
    ├── 部署手册.md            打包 / OSS / Workbench / 回滚 命令模板
    └── 踩坑与修复.md          12 类踩坑与修复记录
```

## 安装

把 `devpsych-website-ops` 文件夹复制到 `~/.claude/skills/`，重启 Claude Code 即可。

之后提到这个网站相关的事（改功能 / 部署 / 分班 / 排查）会自动加载；也可用 `/devpsych-website-ops` 手动调用。

## 文档

- [功能介绍](功能介绍.md) — 这个 Skill 能做什么、覆盖的网站功能、用过的 Skill、Bug 怎么发现和修复
- [架构与文件地图](references/架构与文件地图.md) — 路由 / 接口 / 数据结构 / 前端要点
- [部署手册](references/部署手册.md) — 打包清单、Workbench 命令、回滚
- [踩坑与修复](references/踩坑与修复.md) — 12 类踩坑记录

## License

[MIT](LICENSE)
