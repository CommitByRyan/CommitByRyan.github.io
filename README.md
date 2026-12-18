# Ryan 的技术笔记

> 把做过的事拆开写清楚：为什么这么做、踩了什么坑、最后跑出什么数。

在线访问：**https://commitbyryan.github.io**

基于 [Docsify](https://docsify.js.org/) + GitHub Pages 搭建。无构建步骤，改 Markdown 即改站点，源码就是页面内容。

## 文章

| # | 标题 | 主题 |
| --- | --- | --- |
| 01 | [搭建技术博客：Docsify + GitHub Pages](docs/_posts/01-build-blog-docsify.md) | 站点搭建、方案对比、五个坑 |
| 02 | [大二，我为自己的技术能力打造门户](docs/_posts/02-deploy-navigation-site.md) | 个人导航站从想法到上线 |
| 03 | [给番茄作家后台写一个 MCP 服务](docs/_posts/03-fanqie-writer-mcp.md) | 零依赖 Node、双传输、17 客户端注册 |
| 04 | [长篇小说的状态机](docs/_posts/04-huixie-state-machine.md) | 静态设定与动态状态分离、伏笔四态 |
| 05 | [单章上下文 12k 硬预算](docs/_posts/05-huixie-context-budget.md) | 从 8.7 万字符压到 4 千 |
| 06 | [给 AI 工作流写测试](docs/_posts/06-huixie-testable-workflow.md) | 闸门 fail-open、41 项断言、品牌门禁 |
| 07 | [Hive：把多 Agent 编排做成可恢复的内核](docs/_posts/07-hive-orchestration-core.md) | 执行层级、事件同事务、租约恢复、审批信任根 |
| 08 | [Hive 桌面控制台](docs/_posts/08-hive-desktop-console.md) | sidecar 握手、token、常驻路由、终态 409 |
| 09 | [agent-craft：把「怎么用 Agent」写成仓库](docs/_posts/09-agent-craft.md) | 原则 / 工作流 / 实验 / 决策 / 演进分层 |
| 10 | [发布守门员](docs/_posts/10-github-publish-guardrails.md) | 五条署名红线、规则 6、数量是易腐数据 |
| 11 | [静默科技：一套带理由的视觉约束](docs/_posts/11-quiet-tech-style.md) | 五条硬规则、令牌层与组件层 |
| 12 | [课程项目复盘](docs/_posts/12-coursework-retrospective.md) | 名字债、安全债、分工留痕、可复现交付 |

## 项目

全部项目仓库的汇总页：[docs/projects.md](docs/projects.md)

| 项目 | 类别 | 技术栈 | 状态 |
| --- | --- | --- | --- |
| [huixie](https://github.com/CommitByRyan/huixie) | 写作工具链 | Python 3.10+（零依赖） | v1.0 可用 |
| [fanqie-writer-mcp](https://github.com/CommitByRyan/fanqie-writer-mcp) | 写作工具链 | Node.js（零依赖）· MCP | 可用 |
| [github-publish-guardrails](https://github.com/CommitByRyan/github-publish-guardrails) | 写作工具链 | Markdown 技能包 | v1.2 可用 |
| [agent-craft](https://github.com/CommitByRyan/agent-craft) | Agent 实践 | Markdown + Mermaid | 持续更新 |
| [Hive](https://github.com/CommitByRyan/Hive) | Agent 实践 | Rust · Tokio · Axum · SQLite · Tauri/React | 工程预览 |
| [agenthub-learning](https://github.com/CommitByRyan/agenthub-learning) | Agent 实践 | React 19 · Vite 7 · TanStack Router · Tailwind CSS v4 | 可用 · 本机账号 · 在线演示 |
| [CommitByRyan.github.io](https://github.com/CommitByRyan/CommitByRyan.github.io) | 个人站点 | Docsify + GitHub Pages | 维护中 |
| [Ryan-links](https://github.com/CommitByRyan/Ryan-links) | 个人站点 | Vue 3 + Vite | 维护中 |
| [quiet-tech-style](https://github.com/CommitByRyan/quiet-tech-style) | 设计规范 | 纯 CSS + 令牌 | v1.0 可用 |
| [EchoLingo](https://github.com/CommitByRyan/EchoLingo) | 语言与效率 | Python 3.12 · faster-whisper · NLLB-200 · Tkinter | v0.1 可用 |
| [dsa-visual-lab](https://github.com/CommitByRyan/dsa-visual-lab) | 可视化学习 | Taro 4.2 · React 18 · TypeScript · GitHub Pages | 可用 · 在线演示 |
| [dual-system-info-manager](https://github.com/CommitByRyan/dual-system-info-manager) | 信息系统 | React 19 · Vite 7 · TanStack Router · Supabase · Tailwind CSS v4 | 免费直发 · 独立注册 · 馆藏档案终端视觉 · 在线演示 |
| [object-profile-studio](https://github.com/CommitByRyan/object-profile-studio) | 内容生产 | Remotion 4 · React 19 · TypeScript · Node MCP · Python TTS | 模板 v1 · 可复用 |
| [online-cinema-ticket](https://github.com/CommitByRyan/online-cinema-ticket) | 课程项目 | Spring Boot + MyBatis + Thymeleaf | 结项 |
| [parking-lot-management-system](https://github.com/CommitByRyan/parking-lot-management-system) | 课程项目 | JSP + Servlet + MySQL | 结项 |
| [ParkingWeb](https://github.com/CommitByRyan/ParkingWeb) | 课程项目 | 材料归档（PPT / 报告） | 归档 |

按用途分为写作工具链（huixie、fanqie-writer-mcp、github-publish-guardrails）、Agent 实践（Hive、agent-craft、agenthub-learning）、个人站点（本站、Ryan-links）、设计规范（quiet-tech-style）、语言与效率（EchoLingo）、信息系统（dual-system-info-manager）、可视化学习（dsa-visual-lab）、内容生产（object-profile-studio）、课程项目（点餐系统、停车场管理系统、材料归档），每条标注技术栈、规模与状态。课程项目如实标注小组规模，不写成个人作品。

## 目录结构

```
.
├─docs/                          # GitHub Pages 发布目录
│  ├─index.html                  # Docsify 入口与配置
│  ├─README.md                   # 首页（站点门面 + 索引）
│  ├─projects.md                 # 项目总览（全部项目仓库）
│  ├─_sidebar.md                 # 侧边栏目录（分组）
│  ├─_404.md                     # 404 页面
│  ├─assets/theme.css            # 首页品牌化主题（暗色首屏、数字条、滚动入场）
│  ├─_posts/                     # 文章正文，按编号排序
│  │  ├─01-build-blog-docsify.md
│  │  ├─02-deploy-navigation-site.md
│  │  ├─03-fanqie-writer-mcp.md
│  │  ├─04-huixie-state-machine.md
│  │  ├─05-huixie-context-budget.md
│  │  ├─06-huixie-testable-workflow.md
│  │  ├─07-hive-orchestration-core.md
│  │  ├─08-hive-desktop-console.md
│  │  ├─09-agent-craft.md
│  │  ├─10-github-publish-guardrails.md
│  │  ├─11-quiet-tech-style.md
│  │  └─12-coursework-retrospective.md
│  └─.nojekyll                   # 禁用 Jekyll，否则 _posts/_sidebar 会被忽略
├─LICENSE
└─README.md
```

## 本地预览

```bash
npm i docsify-cli -g
docsify serve docs
```

打开 http://localhost:3000。改 Markdown 保存即生效，无需重启。

## 写新文章

1. 在 `docs/_posts/` 新建 `NN-slug.md`（编号连续，文件名用英文）；
2. 在 `docs/_sidebar.md` 对应分组下加一行；
3. 在 `docs/README.md` 的文章表和本文件的文章表各加一行；
4. 文末加「上一篇 / 下一篇」互链。

```markdown
- **徽写 · 长篇写作工作流**
  - [04 长篇小说的状态机](_posts/04-huixie-state-machine.md)
  - [07 新文章标题](_posts/07-your-post.md)
```

## 部署

GitHub Pages，配置为 **main 分支 / docs 目录**：

1. 推送到 `main`；
2. 仓库 Settings → Pages → Source 选 `main`、目录选 `/docs`；
3. 等 1–2 分钟生效。

## 约定

- 首页只当门面：介绍 + 文章索引 + 项目索引，正文一律放 `_posts/`；
- 文件名统一 `NN-english-slug.md`，标题写中文；
- 涉及真实项目的数据做脱敏，只保留结构与量级；
- 不放「十分钟入门」式整理稿：每篇对应一个真实落地的项目。

## License

MIT
