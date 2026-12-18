<div class="lp">
<div class="lp-hero">
<div class="lp-eyebrow">Tech Notes · Since 2025</div>
<h1>把做过的事<br>拆开写清楚<em>。</em></h1>
<p class="lead">不写「十分钟入门」式的整理稿。每篇对应一个真实落地的项目：为什么这么做、踩了什么坑、最后跑出什么数。代码能跑，数据可复现。</p>
<div class="lp-nav">
<a class="is-primary" href="#/_posts/07-hive-orchestration-core.md">读最新一篇 →</a>
<a href="#/projects.md">项目总览</a>
<a href="https://github.com/CommitByRyan">GitHub</a>
</div>
<div class="lp-stats">
<div><b>12</b><span>技术笔记</span></div>
<div><b>16</b><span>项目仓库</span></div>
<div><b>95.3<i>%</i></b><span>上下文压缩</span></div>
<div><b>41</b><span>端到端断言</span></div>
</div>
<div class="lp-scroll">Scroll to explore</div>
</div>

<div class="lp-sec lp-reveal">
<div class="lp-head">
<div class="no">01</div>
<h2>在做的事</h2>
<p>四个项目，两条主线：把长篇写作里能用程序保证的部分拿走，把多 Agent 执行做成可恢复的内核。</p>
</div>
<div class="lp-cards">
<a class="lp-card" href="#/_posts/07-hive-orchestration-core.md">
<div class="kicker">Rust · Tauri</div>
<h3>Hive · 多 Agent 工作台</h3>
<p>Mission → Run → Node 的可恢复编排内核，状态与事件同事务提交，桌面端以 sidecar 闭环。</p>
<div class="meta">15 crate · 470 项测试 · 工程预览</div>
</a>
<a class="lp-card" href="#/_posts/04-huixie-state-machine.md">
<div class="kicker">Python · 零依赖</div>
<h3>徽写 · 长篇写作工作流</h3>
<p>静态设定与动态状态分离，伏笔四态，单章上下文硬预算 12,000 字符，节拍器先于正文。</p>
<div class="meta">28 文件 · 41 项断言 · MIT</div>
</a>
<a class="lp-card" href="#/_posts/03-fanqie-writer-mcp.md">
<div class="kicker">Node.js · MCP</div>
<h3>番茄作家后台 MCP 服务</h3>
<p>平台没有公开 API，于是把网页后台变成 9 个工具，让「传第 1 到 20 章」变成一句话。</p>
<div class="meta">9 工具 · 双传输 · 17 客户端</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">Markdown · 技能包</div>
<h3>发布守门员</h3>
<p>推送前校验五条署名红线；推送后同步项目页、首页与根 README 的全部项目索引。</p>
<div class="meta">v1.2 · 纯提示词 · MIT</div>
</a>
</div>
</div>

<div class="lp-sec is-alt lp-reveal">
<div class="lp-head">
<div class="no">02</div>
<h2>技术笔记</h2>
<p>按编号排序，从搭站到状态机，每篇都能独立读完。</p>
</div>
<div class="lp-list">
<a class="lp-item" href="#/_posts/01-build-blog-docsify.md">
<span class="no">01</span>
<span class="ttl">搭建技术博客：Docsify + GitHub Pages<small>零构建方案的四选一比较，以及五个必踩的坑</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/02-deploy-navigation-site.md">
<span class="no">02</span>
<span class="ttl">大二，我为自己的技术能力打造门户<small>Vite 子路径、幽灵文件、CORS：四个部署深坑</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/03-fanqie-writer-mcp.md">
<span class="no">03</span>
<span class="ttl">给番茄作家后台写一个 MCP 服务<small>stdout 不能有杂音；抓鉴权要站在页面里面看</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/04-huixie-state-machine.md">
<span class="no">04</span>
<span class="ttl">长篇小说的状态机<small>为什么单个 resolved 布尔位不够用</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/05-huixie-context-budget.md">
<span class="no">05</span>
<span class="ttl">单章上下文 12k 硬预算<small>从 8.7 万字符压到 4 千，关键信息一条不少</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/06-huixie-testable-workflow.md">
<span class="no">06</span>
<span class="ttl">给 AI 工作流写测试<small>最危险的不是脚本报错，是报错时被判成通过</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/07-hive-orchestration-core.md">
<span class="no">07</span>
<span class="ttl">Hive：把多 Agent 编排做成可恢复的内核<small>221 个提交、40,443 行 Rust 的取舍</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/08-hive-desktop-console.md">
<span class="no">08</span>
<span class="ttl">Hive 桌面控制台：Tauri + sidecar 的四个坑<small>随机端口、内存 token、常驻路由与 409</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/09-agent-craft.md">
<span class="no">09</span>
<span class="ttl">agent-craft：把「怎么用 Agent」写成仓库<small>原则、工作流、实验、决策与演进分层</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/10-github-publish-guardrails.md">
<span class="no">10</span>
<span class="ttl">发布守门员：把「我记得要检查」变成「每次都被检查」<small>五条署名红线与规则 6 的站点同步</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/11-quiet-tech-style.md">
<span class="no">11</span>
<span class="ttl">静默科技：一套带理由的视觉约束<small>五条硬规则，每条都写着为什么</small></span>
<span class="arrow">→</span>
</a>
<a class="lp-item" href="#/_posts/12-coursework-retrospective.md">
<span class="no">12</span>
<span class="ttl">课程项目复盘：点餐系统与停车场<small>名字债、安全债与可复现交付</small></span>
<span class="arrow">→</span>
</a>
</div>
</div>

<div class="lp-sec lp-reveal">
<div class="lp-head">
<div class="no">03</div>
<h2>项目</h2>
<p>十六个项目仓库，按用途分九组。课程项目如实标注小组规模，不写成个人作品。</p>
</div>
<div class="lp-cards">
<a class="lp-card" href="#/projects.md">
<div class="kicker">01 / Toolchain</div>
<h3>写作工具链</h3>
<p>徽写、番茄作家后台 MCP、发布守门员。都是「让重复劳动离开手工」这一类。</p>
<div class="meta">3 个仓库</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">02 / Agent practice</div>
<h3>Agent 实践</h3>
<p>本地优先的 Agent 执行内核与桌面控制台，以及稳定原则、可复用工作流和可追溯的使用演进。</p>
<div class="meta">3 个仓库 · 持续更新</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">03 / Sites</div>
<h3>个人站点</h3>
<p>本站（Docsify + Pages）与导航页（Vue 3 + Vite），都托管在 GitHub Pages。</p>
<div class="meta">2 个仓库</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">04 / Design</div>
<h3>设计规范</h3>
<p>静默科技：暗色只在首屏、单一强调色、发丝线分隔。含令牌、组件层、规范文档与可粘贴 prompt。</p>
<div class="meta">1 个仓库 · 含在线演示</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">05 / Language</div>
<h3>语言与效率</h3>
<p>EchoLingo：本地优先的英中实时同声传译舱，系统声音进、双语字幕出，默认离线。</p>
<div class="meta">1 个仓库 · CPU-only</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">06 / Information systems</div>
<h3>信息系统</h3>
<p>双系统信息管理平台：内置管理员维护账号与订阅推送，普通用户可独立注册，馆藏档案终端视觉适配桌面与手机。</p>
<div class="meta">1 个仓库 · 独立注册 · 馆藏档案终端视觉 · 在线演示</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">07 / Learning</div>
<h3>可视化学习</h3>
<p>数据结构与算法状态帧动画：25 个可视化单元，25 道例题各配 Python / C++ / Java 三份注释实现。</p>
<div class="meta">1 个仓库 · 双端构建 · 在线演示</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">08 / Content production</div>
<h3>内容生产</h3>
<p>vibe-motion-template：题材无关的 Remotion 动效工作流，横竖版独立构图、抽帧验收与草稿优先发布。</p>
<div class="meta">1 个仓库 · 模板 v0.1 · 可复用</div>
</a>
<a class="lp-card" href="#/projects.md">
<div class="kicker">09 / Coursework</div>
<h3>课程项目</h3>
<p>Spring Boot 点餐系统、JSP 停车场管理系统、材料归档。小组作业，分工已留痕。</p>
<div class="meta">3 个仓库</div>
</a>
</div>
</div>

<div class="lp-sec is-alt lp-reveal">
<div class="lp-head">
<div class="no">04</div>
<h2>关于</h2>
</div>
<div class="lp-about">
<div>
<p>计算机专业在读。日常在写代码、写小说，把两者的流程互相借。</p>
<p>写作上的问题（状态管理、一致性校验、可复现的验收）拿去改软件工程，反过来也一样——<strong>长篇小说的连贯性问题，本质是一个数据一致性问题</strong>。</p>
<p>这也是「徽写」的起点：不是让模型写得更华丽，而是让一本写到两百章的书，仍然记得第三章那把钥匙在谁手里。</p>
</div>
<div class="lp-facts">
<div><span>站点</span><b>Docsify + Pages</b></div>
<div><span>主力语言</span><b>Rust / Python / Java / JS</b></div>
<div><span>在写</span><b>长篇连载 · 技术笔记</b></div>
<div><span>许可</span><b>MIT</b></div>
<div><span>仓库</span><b>CommitByRyan</b></div>
</div>
</div>
</div>

<div class="lp-foot">
<span>© 2026 Ryan</span>
<span class="sep">·</span>
<a href="https://github.com/CommitByRyan">GitHub</a>
<span class="sep">·</span>
<a href="https://github.com/CommitByRyan/CommitByRyan.github.io">本站源码</a>
<span class="sep">·</span>
<a href="#/projects.md">项目总览</a>
</div>
</div>
