---
name: devpsych-website-ops
description: 《发展心理学》AI 成长学伴网站（xinlifazhan.cn / devpsych-ai-companion）的维护、迭代与部署流程。当用户要改这个网站的功能、样式或文案，修 bug，部署上线，管理学生数据（分班 / 导入 / 清理），或排查线上问题时使用。
---

# 《发展心理学》AI 成长学伴 · 运维与迭代

## 一、项目速览

| 项 | 值 |
|---|---|
| 代码目录 | `devpsych-ai-companion/`（**非 git 仓库**） |
| 进度主记录 | `progress.md`（**动手前先读最新一节**） |
| 方案 / 知识库 | `D:\知识库\知识库\方案\发展心理学AI成长学伴-*.md` |
| 线上地址 | http://xinlifazhan.cn |
| 服务器 | 阿里云新加坡 · Ubuntu 24.04 · Node 18 · pm2 进程 `devpsych` · 80 端口 |
| 视频托管 | 阿里云 OSS 深圳 `devpsych-video-cn`（公共读 + 防盗链） |
| 记忆宫殿 | wing `devpsych-ai-companion` / room `progress` |

**三个入口**：
- 桌面端 `http://xinlifazhan.cn/index.html`
- 手机端 `http://xinlifazhan.cn/mobile/mobile.html`
- 管理台 `http://xinlifazhan.cn/admin.html`

## 二、技术栈

- **后端**：Node.js 原生 `http` 模块 —— `server.js`（主服务）+ `lib/store.js`（数据层）+ `lib/admin.js`（管理接口），**零 npm 运行时依赖**
- **前端**：纯 HTML/CSS/JS，无框架
  - 桌面端：`index.html` + `js/app.js` + `js/api.js` + `css/style.css`
  - 手机端：`mobile.html`（**单文件，CSS/JS 全内联**）
  - 管理端：`admin.html` + `js/admin.js` + `css/admin.css`
- **数据**：文件存储
  - `data/students/{sid}.json` — 每个学生一个文件
  - `data/classes.json` — 老师预设的班级列表
  - `data/admin.json` — 管理员密码哈希（不要外传）
  - `data/config.json` — API Key（不要外传）
  - `data/logs/` — 错误日志与 API 统计

## 三、红线（务必遵守）

1. **SSH 从国内连不上**（22 / 22022 均 `Connection reset`）→ 改服务器只能在**阿里云 Workbench** 网页终端操作
2. **文件上传通道不稳定**：Workbench 上传、OSS 网页上传大文件常报「文件上传服务暂时不可用」→ 走 **OSS 中转**：上传深圳 OSS → 服务器 `curl` 下载
3. **学生数据只新增不覆盖**：线上有真实学生（2024 级 40 人等），改学生文件前先备份
4. **绝不把密码 / AccessKey / API Key 放进打包文件**（`data/admin.json`、`data/config.json`、`.env` 一律排除）
5. 改前端后要处理缓存：`index.html` 的 `js/app.js?v=` 版本号必须改
6. 部署命令**整段复制**给用户，不要手敲（曾出现 `m -rf` 掉字、粘贴吞字等事故）
7. 先本地改、本地看效果、用户确认后再上线

## 四、标准工作流

### 1. 本地改

- 先读 `progress.md` 最后一节 + 要改的代码（先读再写）
- 改完做语法检查：
  - `node --check server.js lib/store.js lib/admin.js js/admin.js`
  - `mobile.html` 内联脚本：把 `<script>` 内容用 `new Function(...)` 检查
- 本地预览：`node server.js` → `http://localhost:3000`
  - 管理台 `http://localhost:3000/admin.html`
  - 手机端 `http://localhost:3000/mobile.html`
- **等用户确认本地效果后再上线**

### 2. 上线部署（详细命令见 `references/部署手册.md`）

1. 本地打包 `tar.gz`：只含代码 + `data/classes.json`
2. 上传深圳 OSS `devpsych-video-cn`
3. Workbench：`curl` 下载 → `tar -xzf` → `cp` 覆盖 → `node --check` → `pm2 restart devpsych`
4. 公网验证：页面 200 / 新接口返回 401（路由存在）/ 新代码字符串能搜到

### 3. 收尾

- 更新 `progress.md`、知识库《发展心理学AI成长学伴-开发进度.md》、记忆宫殿抽屉

## 五、常见任务速查

| 任务 | 要点 |
|---|---|
| 改管理端 | `admin.html` + `js/admin.js` + `css/admin.css`；接口在 `lib/admin.js` |
| 改手机端 | `mobile.html` 单文件（内联 CSS/JS），改完用 `new Function` 查语法 |
| 改后端 | `server.js` / `lib/store.js` / `lib/admin.js` → **必须 `pm2 restart devpsych`** |
| 学生分班 | 管理台「管理班级」建班 → 学生行下拉 / 批量分班；接口 `POST /api/admin/assign-class` |
| 看线上数据 | Workbench 里 `node -e "require('./lib/store.js').listStudents()..."` |
| 线上问题排查 | 见 `references/踩坑与修复.md` |

## 六、数据结构要点

- `data/students/{sid}.json`：
  `{ sid, name, className, mastery, radar, quiz, totalMessages, lastActive, topQuestions, questions, modeActivity }`
  - `className` 是**单值**（一人只能属于一个班）；`mergeStudent` 保留 `existing.className`，学生上报不会覆盖班级
- `data/classes.json`：老师预设的班级列表（字符串数组）
- 学生上报接口 `/api/stats`；管理接口都在 `/api/admin/*`（需管理员 token）

## 七、参考资料

- `references/架构与文件地图.md` — 架构与文件地图
- `references/部署手册.md` — 部署命令模板
- `references/踩坑与修复.md` — 踩坑与修复记录
- `功能介绍.md` — 本 Skill 的功能介绍（Word 版：`功能介绍.docx`）
- 知识库 `D:\知识库\知识库\方案\发展心理学AI成长学伴-开发进度.md` — 全部历史迭代（一 ~ 十二章）

## 八、建设过程中用过的 Skill

| Skill | 用在哪 |
|---|---|
| `karpathy-guidelines` | CLAUDE.md 十条军规（先读再写 / 极简主义 / 精准手术 / 验证 / 调试…） |
| `planning-with-files` | `task_plan.md` · `findings.md` · `progress.md` 文件化任务规划 |
| `theme-factory` | 早期主题探索（「晨露书房」「经典学术」「现代学园」三套定制主题） |
| `taste-skill` | 8/13 审美审计 → 全站视觉统一（E 融合版：暖纸 / 深蓝 / 墨绿 / 琥珀金） |
| `interface-design` | 8/13 成长面板与管理控制台层级重构 |
| `webapp-testing` | 9/13 全量回归测试（Playwright：桌面 34/34、手机 36/36、公网 11/11） |
| `docx` | 参赛佐证材料 Word 版（00–04 五份） |
| `mempalace` | 进度归档到记忆宫殿（wing `devpsych-ai-companion`） |
