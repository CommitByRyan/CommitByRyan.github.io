# 项目

> 这里是我在 GitHub 上公开的全部项目。按用途分组，每条标注技术栈与当前状态。

关于排序：**不问新旧，只问还在不在用。** 正在维护的排前面，课程结项的排后面——但它们都完整、可跑、有文档，不是交完就删的作业。

## 速览

| 项目 | 类别 | 技术栈 | 状态 |
| --- | --- | --- | --- |
| [huixie](https://github.com/CommitByRyan/huixie) | 写作工具链 | Python 3.10+（零依赖） | v1.0 可用 |
| [fanqie-writer-mcp](https://github.com/CommitByRyan/fanqie-writer-mcp) | 写作工具链 | Node.js（零依赖）· MCP | 可用 |
| [github-publish-guardrails](https://github.com/CommitByRyan/github-publish-guardrails) | 写作工具链 | Markdown 技能包 | v1.2 可用 |
| [agent-craft](https://github.com/CommitByRyan/agent-craft) | Agent 实践 | Markdown + Mermaid | 持续更新 |
| [Hive](https://github.com/CommitByRyan/Hive) | Agent 实践 | Rust · Tokio · Axum · SQLite | 工程预览 |
| [agenthub-learning](https://github.com/CommitByRyan/agenthub-learning) | Agent 实践 | React 19 · Vite 7 · TanStack Router · Tailwind CSS v4 | 可用 · 本机账号 · 在线演示 |
| [CommitByRyan.github.io](https://github.com/CommitByRyan/CommitByRyan.github.io) | 个人站点 | Docsify + GitHub Pages | 维护中 |
| [Ryan-links](https://github.com/CommitByRyan/Ryan-links) | 个人站点 | Vue 3 + Vite | 维护中 |
| [quiet-tech-style](https://github.com/CommitByRyan/quiet-tech-style) | 设计规范 | 纯 CSS + 令牌 | v1.0 可用 |
| [EchoLingo](https://github.com/CommitByRyan/EchoLingo) | 语言与效率 | Python 3.12 · faster-whisper · NLLB-200 · Tkinter | v0.1 可用 |
| [dsa-visual-lab](https://github.com/CommitByRyan/dsa-visual-lab) | 可视化学习 | Taro 4.2 · React 18 · TypeScript · GitHub Pages | 可用 · 三语言代码实验室 · 在线演示 |
| [dual-system-info-manager](https://github.com/CommitByRyan/dual-system-info-manager) | 信息系统 | React 19 · Vite 7 · TanStack Router · Supabase · Tailwind CSS v4 | 免费直发 · 独立注册 · 馆藏档案终端视觉 · 在线演示 |
| [object-profile-studio](https://github.com/CommitByRyan/object-profile-studio) | 内容生产 | Remotion 4 · React 19 · TypeScript · Node MCP · Python TTS | 模板 v1 · 可复用 |
| [online-cinema-ticket](https://github.com/CommitByRyan/online-cinema-ticket) | 课程项目 | Spring Boot + MyBatis + Thymeleaf | 结项 |
| [parking-lot-management-system](https://github.com/CommitByRyan/parking-lot-management-system) | 课程项目 | JSP + Servlet + MySQL | 结项 |
| [ParkingWeb](https://github.com/CommitByRyan/ParkingWeb) | 课程项目 | 材料归档（PPT / 报告） | 归档 |

---

## 一、写作工具链

这组项目解决同一个问题：**把长篇写作中能用程序保证的部分，从人手里拿走。**

### huixie · 徽写

> 长篇写作工作流。状态双层解耦、上下文硬预算、节拍器、写回钩子、发布件标准化。

| | |
| --- | --- |
| 技术栈 | Python 3.10+，零第三方依赖 |
| 规模 | 28 个文件：5 个脚本、6 段提示词、4 份规范、4 个模板 |
| 状态 | v1.0 可用 |

**做了什么**

- **状态双层**：静态设定（世界观、人物）与动态状态（`state.json`：时间线、主角面板、物品栏、活跃 NPC、伏笔池）分离，写作时只信后者；
- **上下文硬预算**：单章 ≤ 12,000 字符，五层配给，超限按 T1–T7 分级降级并**报告降级档位**；
- **节拍器**：正文之前先出 3–4 个冲突节点，校验字数偏差（≤12%）与单拍占比（≤45%）；
- **结构化闸门**：退出码 0/1/2 说话，异常路径不放行；
- **写回钩子**：一章过闸后增量写回状态，按章号幂等；
- **发布件三分离**：纯净正文 / 带元数据 md / manifest（含校验和）。

**验证**：自检 6 组、端到端 41 项断言；实测单章上下文从 87,590 字符压到 4,133（降幅 95.3%）。

📄 相关文章：[04 长篇小说的状态机](_posts/04-huixie-state-machine.md)｜[05 单章上下文 12k 硬预算](_posts/05-huixie-context-budget.md)｜[06 给 AI 工作流写测试](_posts/06-huixie-testable-workflow.md)

### fanqie-writer-mcp

> 番茄小说作家后台的 MCP 服务：把本地稿件目录批量上传成平台章节。

| | |
| --- | --- |
| 技术栈 | Node.js 标准库，零第三方依赖；MCP（stdio + Streamable HTTP） |
| 规模 | 9 个工具、14 个文件、17 个客户端一键注册 |
| 状态 | 可用 |

**解决了什么**：平台没有公开 API，发布只能手工一章一章贴。这个服务用浏览器自动化抓登录态，把后台接口封装成工具，让「把第 1 到 20 章传到某本书」变成一句话。

**几个不那么显然的点**

- `stdout` 只承载 JSON-RPC，日志一律走 `stderr` —— 混一行 `console.log` 就能让整个服务失效；
- 抓鉴权不靠监听网络事件，而是在页面里注入钩子，直接抄页面自己发出的请求头；
- 平台没有章节排序 API，**章节顺序 = 创建顺序**，所以批量上传必须严格按章号走，且默认 `dry_run=true`。

📄 相关文章：[03 给番茄作家后台写一个 MCP 服务](_posts/03-fanqie-writer-mcp.md)

### github-publish-guardrails

> GitHub 发布守门员：推送前校验五条署名红线，推送后同步站点项目索引。

| | |
| --- | --- |
| 形态 | 纯提示词技能包（`SKILL.md` + `README.md` + `LICENSE`），无脚本 |
| 状态 | v1.2 可用 |

五条红线：不改本地 Git 身份；提交信息不加 AI/Agent 署名；不向 README/LICENSE 注入「AI 生成」类标签；版权持有人保持作者本人；提交与发布文案用维护者第一人称或 Conventional Commits。

触发词覆盖「上传 / 提交 / 推送 / 发布 / 打 tag / 开 PR / 部署 Pages / 新增仓库」。

它在 v1.1 加了第六条规则：**发布后必须同步本站的项目索引**。v1.2 把这条规则收紧为“全部关联文档一次同步”：项目页速览与正文、首页总数与分类卡、根 README 完整项目表必须同时更新；根 README 没有项目表时先补建，不能只改一段说明文字。

完整性判定也写进了规则：新项目同时出现在两个主要项目索引中、所有数量能相互对上、Pages 构建成功、链接有落点，发布才算完成。规则还写明「数量是易腐数据」——写死「N 个公开仓库」就得每次同步，连续两次忘记就降级为 `N+`。

它的价值在于把「我记得要检查」变成「每次都被检查」。这条规则的第一次执行对象就是它自己：本站的项目页正是在它上线后同步的。

📄 相关文章：[10 发布守门员](_posts/10-github-publish-guardrails.md)

---

## 二、Agent 实践

### Hive

> 本地优先的多 Agent 工作台：把任务拆成可并行、可恢复的 DAG，在单进程内统一调度、审批与持久化。

| | |
| --- | --- |
| 技术栈 | Rust 2021、Tokio、Axum、SQLite（WAL）· Tauri 2 + React 19 桌面端 |
| 规模 | 15 个 crate；Rust 470 项测试通过、1 项忽略；桌面端 35 项测试通过、1 项跳过 |
| 状态 | 工程预览 · 桌面控制台可用 |

**核心设计**

- **统一执行层级**：`Mission → Run → Node → Agent Session → Turn`，状态机、租约、重试和取消都在同一内核内处理；
- **事件是权威增量**：状态转移与事件同事务提交，客户端按 `seq` 游标补偿，进程重启后可恢复未完成节点；
- **节点级资源边界**：每个节点拥有独立 lease、attempt、预算和审批，不因单个节点等待而阻塞其他并行分支；
- **写入隔离**：代码 Agent 默认进入独立 Git worktree，通过结构化 Handoff 交接，由集成者预览、合并与回收；
- **安全默认拒绝**：路径、网络、Shell 和副作用工具统一经过策略与审批；Windows 文件访问走授权句柄，模型出网固定到已校验地址。
- **桌面控制台**：Tauri 壳承载本地 sidecar，对话、编排、审查、设置四页共享常驻路由状态；中文 / English 可即时切换并持久化，终态任务仍以 `HTTP 409 · mission_not_accepting_messages` 拒绝追加消息。

**当前边界**：H01–H15 已收口；当前 `main` 上 Rust 470 项测试通过、1 项忽略，桌面 `npm run build` 通过、Vitest 35 项通过、1 项跳过。代码签名、自动更新与云端发布仍未开始。

📄 相关文章：[07 编排内核](_posts/07-hive-orchestration-core.md)｜[08 桌面控制台](_posts/08-hive-desktop-console.md)｜[仓库](https://github.com/CommitByRyan/Hive)

### agent-craft

> 我的 Agent 使用手册与迭代轨迹：稳定原则、可复用工作流、实验记录与可视化思想历程。

| | |
| --- | --- |
| 技术栈 | Markdown + Mermaid，无构建依赖 |
| 规模 | 首版 17 个文件、15 篇 Markdown |
| 状态 | 持续更新 |

**它解决什么**：把分散在全局指令、技能仓库、文章和日常对话里的使用方法集中起来。仓库不把结论和过程混成一锅，而是分成五层：

- **原则**：变化最慢，回答“什么情况下应该怎么做”；
- **工作流**：已经跑通的重复任务，回答“怎样稳定完成”；
- **实验**：有假设、执行过程与可复核结果；
- **决策**：记录重要取舍、代价和复查条件；
- **演进**：用时间线与关系图保留认识如何改变。

**为什么单独建仓**：稳定习惯、一次性实验和时间线有不同的更新频率。全部写进一个 `AGENTS.md` 会越来越臃肿；只留最终结论，又会丢掉“为什么后来改了做法”。仓库用结构把这些内容分开，再用模板保证新记录不会漏掉证据。

📄 相关文章：[09 agent-craft](_posts/09-agent-craft.md)｜[仓库](https://github.com/CommitByRyan/agent-craft)

### agenthub-learning · AgentHub 学习站

> 从 Meoo 免费体验项目逐页迁出的 AI Agent 系统学习站，保留课程、项目与资源索引，并在 GitHub Pages 上继续公开访问。

| | |
| --- | --- |
| 技术栈 | React 19、Vite 7、TanStack Router、Tailwind CSS v4 |
| 规模 | 63 个源码 / 配置文件；含 Edge Function、数据库迁移与 GitHub Actions |
| 状态 | 可用 · 在线演示 |

**迁移与部署**：源码从预览页面的 `?raw` 模块与 source map 恢复，清理运行平台注入脚本后补齐 Vite 配置、CI 与 Pages 工作流。构建时从 GitHub Actions Variables 注入公开配置，避免把值写死在仓库里。

**站点能力**：课程、项目与资源分类浏览；用户名密码与邮箱验证码注册均在本机完成，密码只保存随机盐与 SHA-256 摘要；学习进度按账号保存在浏览器。`base` 路径按 `/agenthub-learning/` 构建，`public/404.html` 负责深层路由回退。

> **账号边界**：原 Supabase 免费体验环境到期后不可用，现已移除账号与进度对它的依赖；本地账号和进度不会跨设备同步。

📄 [仓库](https://github.com/CommitByRyan/agenthub-learning)｜[在线演示](https://commitbyryan.github.io/agenthub-learning/)

---

## 三、个人站点

### CommitByRyan.github.io

> 本站。Docsify + GitHub Pages，无构建步骤。

| | |
| --- | --- |
| 技术栈 | Docsify 4、GitHub Pages（main / docs）、jsDelivr CDN |
| 状态 | 维护中 |

源码即内容：新增文章＝加一个 Markdown 文件加一行侧边栏。支持全文搜索、分组侧边栏、代码高亮、阅读进度条、上一篇/下一篇。

📄 [在线访问](https://commitbyryan.github.io/)｜[01 搭建过程](_posts/01-build-blog-docsify.md)

### Ryan-links

> 个人导航页，汇集 GitHub、博客与技术入口。

| | |
| --- | --- |
| 技术栈 | Vue 3（Composition API）+ Vite 5，原生 CSS，无 UI 框架 |
| 状态 | 维护中 |

单页应用，构建产物为纯静态文件，直接托管在 GitHub Pages 的子路径下。

这里踩过一个典型坑：Vite 默认生成绝对路径资源引用，部署到 `/Ryan-links/` 子目录后全 404，必须设 `base: './'`。

📄 [在线访问](https://commitbyryan.github.io/Ryan-links/)｜[02 部署与排错全记录](_posts/02-deploy-navigation-site.md)

---

## 四、设计规范

### quiet-tech-style · 静默科技

> 一套「有科技感但成熟克制」的界面规范。暗色只在首屏、强调色只有一个、分隔用发丝线不用阴影。

| | |
| --- | --- |
| 技术栈 | 纯 CSS（令牌层 + 组件层），零依赖、零框架 |
| 规模 | 8 个文件：2 份 CSS、3 份文档、1 份 prompt、1 个演示页 |
| 状态 | v1.0 可用 |

**它是什么**：不是主题皮肤，是一套**带理由的约束**。五条硬规则——单一强调色、暗色只进首屏、发丝线分隔、等宽字体只做标记、圆角 ≤2px——每条都写了"为什么"，因为风格会被模仿，理由才会被复用。

**三种用法**

1. **直接引 CSS**：`tokens.css` 定色与字号，`theme.css` 提供 `qt-*` 组件；
2. **复制 prompt**：`prompt.md` 整段丢给模型，替换占位符即可生成同风格页面；
3. **装成技能**：`SKILL.md` 放入技能目录，说"做个科技感但克制的落地页"自动触发。

**本站就用它**：你现在看到的暗色首屏、编号版块、发丝线分隔，都来自这套规范。

📄 相关文章：[11 静默科技](_posts/11-quiet-tech-style.md)｜[在线演示](https://commitbyryan.github.io/quiet-tech-style/)｜[仓库](https://github.com/CommitByRyan/quiet-tech-style)

---

## 五、语言与效率

### EchoLingo · 回响同传

> 本地优先的英中实时同声传译舱：系统声音进，双语字幕出；默认不联网，音频不出机器。

| | |
| --- | --- |
| 技术栈 | Python 3.12、Tkinter/ttk、faster-whisper、CTranslate2、NLLB-200、SQLite |
| 规模 | 24 个 Python 源文件、约 3,042 行；另 3 个 pytest 文件 |
| 状态 | v0.1 可用 |

**核心链路**：系统回环 / 麦克风 → 16 kHz PCM → 能量 VAD → `faster-whisper small.en` int8 → `NLLB-200 distilled 600M` int8 → 双语字幕。

**界面**：ECHO COCKPIT 三栏舞台，`LIVE / LOG / CFG / FM` 导航，Focus Mode，遥测侧栏，置顶 / 半透明 / 点击穿透悬浮层；1080 / 900 / 760 三档布局验收通过。

**性能与边界**：CPU-only；本机 UI 探针空载约 1.56% 单核、实时约 2.73% 单核；真实字幕延迟约 1.5–3 秒，不是 <500 ms 会议同传。默认离线，云端 provider 可选，Key 只走环境变量。

📄 [仓库](https://github.com/CommitByRyan/EchoLingo)

---

## 六、信息系统

### dual-system-info-manager · 双系统信息管理平台

> 面向两套业务体系的条目归档与订阅下发平台：普通用户可独立注册，管理员维护账号与订阅推送，订阅链接直达用户工作台。

| | |
| --- | --- |
| 技术栈 | React 19、Vite 7、TanStack Router、TanStack Query、Supabase（PostgreSQL + RLS + Edge Functions）、Tailwind CSS v4、Radix UI |
| 规模 | 73 个源文件、约 36 万字节；含 `functions/` 边缘函数与 `migrations/` SQL |
| 状态 | 免费直发 · 独立注册 · 内置管理员 · 馆藏档案终端视觉 |

**角色与流程**：公开页可独立注册普通账号，注册后只获得用户角色；管理员账号由数据库迁移内置，登录后进入管理端。管理员负责建号、审阅与订阅推送，用户维护自己的信息条目；订阅链接推送后用户立即可见，收款由管理员线下处理。

**数据边界**：条目与账号数据落在 Supabase，行级安全策略（RLS）保证用户只能读到自己的记录；建号与推送这类高权限动作走 Edge Functions，前端拿不到 service role 密钥。

**部署**：静态站点托管在 GitHub Pages 子路径 `/dual-system-info-manager/`，构建时注入 `VITE_BASE_PATH`，路由使用 `basepath` 前缀，`public/404.html` 做 SPA 回退，刷新深层路由不会落到 GitHub 的 404。

**界面**：以“馆藏档案终端”为设计系统：深墨索引栏、灰绿纸面工作区与陶土色状态标记构成统一语言；登录与注册页是深墨档案封面加纸面表单，管理端与用户工作台共用方角台账、等宽编号、状态标签、加载/空态和输入反馈，通过桌面与手机视口截图及静态检测。

> **边界说明**：登录、建号与推送依赖 Supabase 云端项目，上游免费额度到期后仅静态页面可用。数据表结构与边缘函数源码都在仓库里，换一套自己的 Supabase 项目即可重新跑通。

📄 [仓库](https://github.com/CommitByRyan/dual-system-info-manager)｜[在线演示](https://commitbyryan.github.io/dual-system-info-manager/)

---

## 七、可视化学习

### dsa-visual-lab · 数据结构看得见

> 用状态帧动画拆解 25 个数据结构与算法单元，并为每道例题配 Python / C++ / Java 三份逐行注释实现。

| | |
| --- | --- |
| 技术栈 | Taro 4.2、React 18、TypeScript、Vite、Tailwind CSS v4、Zustand |
| 规模 | 25 个可视化单元、25 道三语言例题；H5 与微信小程序双端构建 |
| 状态 | 可用 · 在线演示 |

**核心设计**

- **状态帧动画**：每一帧保存完整节点与连线快照，前进、后退、拖动进度都直接取帧，不依赖反向计算；
- **双向定位**：动画帧与源码通过伪代码行号关联，可从动画跳到对应代码行，也可从代码回到动画步骤；
- **本地优先**：学习进度、收藏和播放偏好只写本机存储，不依赖账号；
- **双端交付**：H5 自动部署到 GitHub Pages，微信小程序产物输出到 `dist/`；
- **诚实边界**：小程序内没有编译与判题环境，代码实验室只做阅读、着色与样例输出对拍。

> **云端边界**：项目从 Meoo 免费体验项目完整迁出；免费云服务到期后，公开 H5 使用本地素材与占位云端配置运行，页面和学习功能不受影响。判题转发函数与数据库迁移仍保留在仓库中，重新配置自己的 Supabase 项目即可再接真实判题。

📄 [仓库](https://github.com/CommitByRyan/dsa-visual-lab)｜[在线演示](https://commitbyryan.github.io/dsa-visual-lab/)

---

## 八、内容生产

这组把选题、研究、制作、配音和发布拆成可重复的流水线。**不是「自动生成视频」**：事实核验、判断和终审留给人，重复劳动交给程序。

### object-profile-studio · 万物剖面工作台

> 「万物剖面」的可复刻内容生产模板：用画面解释物件背后的系统与代价，默认草稿，不自动替人做价值判断。

| | |
| --- | --- |
| 技术栈 | Remotion 4.0.550、React 19、TypeScript、Node.js MCP、Python 3.11+、edge-tts |
| 规模 | 59 个文件；G0–G7 八道门、V03 52s 视觉基准、唯一配音链、头条/抖音双 MCP |
| 状态 | 模板 v1 · 可复用 |

**核心设计**

- **内容门禁**：没有「系统 + 代价」不立项；没有 3 个一手来源 + 1 次采访不进入分镜。
- **视觉基准**：V03 竖屏样片固定 1080×1920 / 30fps 的构图、层级和运动下限；横版主片与竖屏切片必须独立制作。
- **唯一配音**：固定 `edge-tts` / `zh-CN-YunjianNeural` / `-2Hz` / 1.06–1.42 语速，房间底噪与 -18 LUFS 响度写入脚本。
- **发布安全**：头条/抖音 MCP 默认只存草稿；真实发布要求环境开关、确认参数和 G6 签收同时成立。
- **明确排除**：旧成片、个人录音、登录态、候选声线和 API Key 不入库。

📄 [仓库](https://github.com/CommitByRyan/object-profile-studio)｜[发布链路](https://github.com/CommitByRyan/object-profile-studio/blob/main/docs/toutiao-publish.md)

---

## 九、课程项目

这组是我在校课程作业。**如实标注：它们是小组项目，不是个人作品。**

### online-cinema-ticket

> 在线点餐系统（O2O）：用户点餐、商家经营、平台管理三类角色。

| | |
| --- | --- |
| 技术栈 | JDK 17、Spring Boot 2.7、MyBatis、Thymeleaf、MySQL、Maven |
| 规模 | 128 个文件，含 GitHub Actions CI |
| 状态 | 课程结项 |

**功能**：用户端（注册登录、菜品分页搜索、购物车、模拟支付、订单多状态查询）；商家端（入驻审核、店铺与菜品管理、接单→制作→完成）；管理端（审核封禁、经营统计）。

**系统能力**：15 分钟未支付自动取消的定时任务、BCrypt 密码加密、统一异常处理与 JSON 返回、PageHelper 分页。

> **仓库名与内容不一致**：`online-cinema-ticket` 是初期的电影票项目名，需求后来改成点餐，仓库名沿用至今。README 开头有显式说明——这类历史包袱不藏，写清楚比改名安全。

📄 相关文章：[12 课程项目复盘](_posts/12-coursework-retrospective.md)

### parking-lot-management-system

> 停车场管理系统：车辆进出、车位监控、收费结算。

| | |
| --- | --- |
| 技术栈 | JSP + Servlet + MySQL + Tomcat 8，MVC 架构 |
| 规模 | 68 个文件，六人小组 |
| 状态 | 课程结项 |

覆盖用户端（登录、出入口、车位可视化）与管理端（车位、IC 卡、临时车辆、固定车主、角色、用户管理 + 报表）。

仓库 README 里保留了完整的**分工表**——六个人各自负责哪块写得清清楚楚。小组作业该这样留痕。

📄 相关文章：[12 课程项目复盘](_posts/12-coursework-retrospective.md)

### ParkingWeb

> 停车场项目的材料归档：项目汇报 PPT 与分散考核报告。

| | |
| --- | --- |
| 内容 | `.pptx` 汇报（含界面截图）、`.docx` 考核报告、IDEA 模块配置 |
| 状态 | 归档 |

代码在 [parking-lot-management-system](https://github.com/CommitByRyan/parking-lot-management-system)，这里是交付材料。分开存是为了让代码仓库保持干净——11 MB 的二进制文档不该和源码混在一起。

📄 相关文章：[12 课程项目复盘](_posts/12-coursework-retrospective.md)

---

## 关于这些仓库的几条约定

**许可**：各仓库以自身 `LICENSE` 为准。课程项目 `online-cinema-ticket` 使用 Apache-2.0；`agent-craft` 与 `EchoLingo` 当前保留所有权利；EchoLingo 依赖的 NLLB-200 权重遵循 CC-BY-NC 4.0。

**课程项目的边界**：小组作业标注团队规模与分工，不写成个人作品。代码能公开是因为课程允许，但署名权属于每个人。

**状态定义**：

| 状态 | 含义 |
| --- | --- |
| 可用 | 有真实使用场景，接口稳定 |
| 维护中 | 还在改，可能有不兼容变更 |
| 工程预览 | 主线可运行，功能与接口仍可能变化 |
| 在线演示 | 有公开可访问的部署，可直接体验 |
| 结项 | 课程已结束，代码保留可跑，不再加功能 |
| 归档 | 仅存材料，不再更新 |

**不再维护的仓库我不删。** 它们记录了当时的技术判断，包括做错的那些——比如给一次课程作业上完整 CI，当时觉得是加分项，现在看是把时间花在了不会被评分的地方。

---

想按主题读技术细节的，去 [文章列表](README.md)；想看具体某个项目的实现，点上面的仓库链接。
