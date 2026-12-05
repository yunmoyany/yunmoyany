# Hi, I'm Jiazan Huang (黄佳赞)

**2027 Undergraduate** in Data Science & Big Data Technology · Wuhan, China  
**Java & Python Full-Stack / AI (RAG & Agent) Developer**  
Contact: `hjz13476676376@163.com`

---

### Featured Open-Source Projects

| Project | Highlights | Tech Stack |
|---|---|---|
| **[`campus-rag-ticket-system`](https://github.com/yunmoyany/campus-rag-ticket-system)**<br>知校园 · RAG 智能问答与工单协同平台 | • 693 份真实文档（100 万+ 字符 / 1,699 向量块），15 张核心表 / 59 个 REST & SSE 接口<br>• Hybrid RAG（`VECTOR / KEYWORD / HYBRID / BM25_RRF`）+ LangChain4j 双引擎零重建切换 + 离线评测（Top-1 / Top-3 / MRR）<br>• `CORE` 数据物理 0 切片隔离、防幻觉引用校验与 5 类场景自动拒答转工单闭环<br>• Redis L1+L2 多级缓存、Lua 原子限流与 30s 退避降级；31 个后端测试类（156 项用例）；纯 SVG 交互校园地图 | `Java 17` `Spring Boot 3.2` `LangChain4j` `MySQL 8` `Redis 7` `Vue 3` `ECharts` `PDF.js` `Docker` |
| **[`my-blog`](https://github.com/yunmoyany/my-blog)**<br>现代全栈个人技术博客系统 | • Spring Security 6 + JJWT 无状态双 Token 轮换（Rotation）与登出 `jti` 黑名单强退<br>• `SETNX` 30 分钟 IP 去重 + Redis Hash 增量实时合并 + 定时 `HINCRBY -delta` 原子回写防并发丢数<br>• `SafeRedisService`（30s 退避降级 + Lua `PTTL` 兜底限流）、列表裁剪消除 N+1、显式状态机建模<br>• pnpm Monorepo（Next.js 15 SSR + React 19 管理后台）+ 前端并发 401 单飞刷新队列 | `Java 21` `Spring Boot 3.4` `Spring Security 6` `MySQL 8` `Redis` `TypeScript` `pnpm Monorepo` `Next.js 15` `React 19` |
| **[`agent-platform`](https://github.com/yunmoyany/agent-platform)**<br>AI 智能体平台（ReAct + RAG + SSE） | • Spring AI `@Tool` 注册 4 个业务工具 + 知识库检索工具，实现 ReAct 自主决策调用循环<br>• 段落聚合 + 300 字滑窗（50 字重叠）切分，独立搭建 Python `fastembed` (`bge-small-zh-v1.5`) 本地向量微服务<br>• SSE 流式对话 + MySQL 最近 20 条多会话记忆；修复智谱 `/v4` 路径 404 及 Java `chunked` 与 Python TCP 分包读取兼容问题 | `Java 21` `Spring Boot 3.5` `Spring AI 1.1` `MySQL 8` `Vue 3` `Python` `fastembed` |
| **[`yunmo-edu-platform`](https://github.com/yunmoyany/yunmo-edu-platform)**<br>YunMo Edu · 云墨教务运营平台 | • 主子表 `@Transactional(rollbackFor)` + `Propagation.REQUIRES_NEW` 独立事务日志留痕<br>• SQL 原子累加违纪记分防并发覆盖；Spring AOP `@Around` 操作审计切面（排除登录/查日志/改密防密码落库）<br>• Vue 3.5 + Vite 6 自研极简 B 端设计系统、`Ctrl / ⌘ + K` 全局命令面板、ECharts 双视图报表与零库演示模式 | `Java 17` `Spring Boot 3.2` `MyBatis-Plus` `MySQL 8` `JWT` `Spring AOP` `Aliyun OSS` `Vue 3.5` `Vite 6` `ECharts` |

---

### Tech Stack

- **Backend**: Java 17/21, Spring Boot 3, Spring Security 6, Spring AOP, MyBatis-Plus, JJWT, JUnit, Python
- **AI & RAG**: LangChain4j, Spring AI, Hybrid RAG (`BM25 + RRF`), Function Calling (`@Tool`), SSE Streaming, Local Embedding (`fastembed`) & Offline Eval
- **Data & Cache**: MySQL 8, Redis 7 (Multi-level Cache, Lua Rate Limiting, Atomic Writeback, Fault Degradation)
- **Frontend**: TypeScript, Next.js 15 (SSR), React 19, TanStack Query, Tailwind CSS, Vue 3, Pinia, Element Plus, ECharts, PDF.js, SVG
- **DevOps & Tools**: Docker Compose, Nginx, Linux, Maven, pnpm Monorepo, Git

---

### Honors

- **Challenge Cup (挑战杯) Provincial 3rd Prize (Hubei)** — Offshore Wind Power Intelligent Monitoring & Data Analysis System (Python data cleaning, statistical analysis & documentation)
