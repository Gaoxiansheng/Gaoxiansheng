<div align="center">

# Gaoooo 👋

### Java 后端工程师 · AI 工程化实践者

**不堆 Demo，做能跑在生产环境的 AI 基础设施。**  
从「统一模型接入」到「Agent 运行时」再到「AI 研发工具」，我在每一层都交付了可自托管、可观测、可测试的完整系统。

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![LLM Gateway](https://img.shields.io/badge/LLM-Gateway-blueviolet)
![Agent](https://img.shields.io/badge/Agent-Harness-9cf?logo=ai&logoColor=white)
![Self-Hosted](https://img.shields.io/badge/Self--Hosted-✓-green)
![MIT](https://img.shields.io/badge/License-MIT-blue)

</div>

---

## 🧭 我是谁

我是一名专注 **AI 工程化** 的 Java 后端工程师。过去一段时间里，我围绕「大模型如何真正落地到工程与研发流程」这条主线，从零构建了 **5 个原创项目**，覆盖从底层模型网关、Agent 执行框架，到研发效能工具与工程脚手架的完整链路。

我不满足于「调通 API」的 Demo——每个项目都带着生产级思维：**清晰的架构边界、插件化扩展、权限与审计、流式与可观测性、严格的测试与质量门禁**。下面是我的能力全景。

---

## 🏗️ 能力全景：一条贯穿「模型 → 智能体 → 研发」的技术主线

```mermaid
flowchart TB
    subgraph L1["① 接入层 · 让所有模型统一可用"]
        UG["UniGate<br/>大模型 API 网关<br/>多协议接入 · 协议转换 · 智能调度 · 安全审计"]
    end
    subgraph L2["② 运行时层 · 让模型能干活"]
        AH["Agent Harness Java<br/>插件化 Agent 框架<br/>ReAct · 工具审批 · MCP · 轨迹观测"]
    end
    subgraph L3["③ 研发效能层 · 让 AI 赋能工程师"]
        CM["Code Map<br/>可交互离线代码地图"]
        ZW["ZenTao Bug Workflow<br/>AI 自动修 Bug 闭环"]
    end
    subgraph L0["④ 工程底座 · 沉淀可复用能力"]
        SC["springboot-commons<br/>开箱即用 Spring Boot 脚手架"]
    end

    UG -->|"统一模型入口"| AH
    AH -->|"Agent 能力输出"| CM
    AH -->|"自动化执行"| ZW
    SC -.->|"工程范式底座"| UG
    SC -.-> AH

    style UG fill:#6DB33F,color:#fff
    style AH fill:#4F8DF7,color:#fff
    style CM fill:#8b5cf6,color:#fff
    style ZW fill:#8b5cf6,color:#fff
    style SC fill:#f59e0b,color:#fff
```

> 这四个层次不是孤立的项目，而是同一套技术判断的逐层展开：**把复杂能力封装成稳定、安全、可扩展的工程系统**。

---

## 🌟 代表项目

### 1️⃣ UniGate — 一个网关，接入所有大模型

> **一个网关，接入所有大模型。** OpenAI / Claude / DeepSeek / Gemini / 智谱 / Moonshot / 通义 / Ollama 统一成一套入口，让 Claude Code、Codex CLI、ChatBox 等工具一套密钥开箱即用。

![UniGate 仪表盘](https://raw.githubusercontent.com/Gaoxiansheng/unigate/main/docs/images/01-dashboard.png)

**我解决了什么**：多套密钥难管理、工具与模型协议绑死、上游宕机无切换、调用不可追溯、成本失控——一次性收口。

**技术亮点**
- **统一中间协议模型**：所有下游协议先解码到统一模型、再编码出去，扩展成本从 O(N×M) 降到 O(N+M)
- **双向协议转换**：OpenAI Chat / Responses / Anthropic Messages ↔ OpenAI 兼容 / Anthropic / Gemini，工具调用与 System 提示无损透传
- **字节级安全 SSE 桥接**：正确处理中文多字节切分、`data:` 前缀差异、`[DONE]` 帧
- **优先级 + 权重双层调度**：主备切换与多活分流一套机制覆盖，含**流式故障转移**
- **安全审计前置**：14 条内置规则、四种策略，`block` 请求在出本机前就被拦截

**面向谁**：需要多模型统一管理的个人开发者与小团队、关注数据合规的私有化部署场景。

`Java 17` `Spring Boot 3.3` `WebClient` `MySQL/H2` `Flyway` `原生 HTML/JS（零前端构建）` · [仓库](https://github.com/Gaoxiansheng/unigate) · [README](https://github.com/Gaoxiansheng/unigate#readme)

---

### 2️⃣ Agent Harness Java — 把大模型从「能聊天」变成「能干活」

> 基于 **Java 17 + Spring Boot 3.3 + DDD 分层** 的插件化 Agent 框架，统一组织模型调用、ReAct 执行、工具调度、权限审批、插件扩展与全链路轨迹观测。

**我解决了什么**：每个项目都要重写一遍「模型调用 → 工具调用 → 结果回填 → 会话管理 → 流式输出」的胶水代码——这套框架把 Agent 运行时的骨架、边界与可观测性提前搭好。

**技术亮点**
- **DDD 七模块边界**：`api / case / domain / infrastructure / trigger / types / app`，领域层保留端口，基础设施层实现适配器
- **ReAct 显式状态机**：工具结果带调用 ID，正常完成 / 步数耗尽 / 异常 / 用户取消四类出口全覆盖
- **可撤销插件生命周期**：SPI + ClassLoader，安装失败时逆序回滚工具、Hook 与提示词
- **统一工具执行路径 + Hook 治理**：内置 / 插件 / MCP 工具归一，前置 Hook 可真正阻断调用
- **安全默认而非事后补救**：环回监听、密钥环境变量化、读写执行网络四类权限、敏感工具审批、MCP 默认关闭
- **事件记录与上下文压缩分离**：原始事件精确审计，摘要 + 近期消息喂给模型且不拆散工具调用配对

**面向谁**：用 Java 做 AI 应用的团队、需要把内部系统封装成工具平台的场景、Agent 架构教学与研究。

`Java 17` `Spring Boot` `MyBatis` `DDD` `MCP/A2A` `SSE` `SPI 插件` · [仓库](https://github.com/Gaoxiansheng/agent-harness-java) · [README](https://github.com/Gaoxiansheng/agent-harness-java#readme)

---

### 3️⃣ Code Map — 一张图看懂任何代码

> 把一次迭代、一个需求、一份 PR 或一个陌生仓库，生成一张**可交互、离线可打开的单文件 HTML 代码地图**。工程树 ⇄ Mermaid 全景/时序/流程图 ⇄ 说明卡三方联动，带 6–10 站主线导览。

![代码地图联动预览](https://raw.githubusercontent.com/Gaoxiansheng/code-spec-map/main/case/roster-esign-onboarding/linkage.png)

**我解决了什么**：新人入职对着几百个类不知从哪看、PR 改了十几个文件评审者串不成链、技术文档与代码脱节、讲解只能贴文件路径。

**技术亮点**
- **单文件离线自包含**：Mermaid 本地打包，零 CDN、零服务端，渲染验收强制检查零外部请求
- **生成 = 换数据，不改引擎**：模板引擎一行不动，只替换 7 个数据结构，产物稳定可版本化
- **两层质量门禁 + 真浏览器验收**：用 Node 22 内置 CDP 直接驱动 Chrome，零 Playwright 依赖，11 项渲染检查全绿
- **联动关键词静态校验**：树节点锚定图内节点，并拦截 Mermaid 语法红线，杜绝「校验通过但白屏」
- **事实纪律写进工作流**：严格区分「已核对行为 / 建议行为 / 已实施行为」，蓝图必须标注目标态

**面向谁**：新人 Onboarding、代码评审、技术分享、迭代复盘——尤其适合 air-gapped 内网与需要归档的场景。真实案例覆盖约 2460 个 Java 文件、11 个顶层模块。

`Node 22` `Mermaid` `CDP` `单文件 HTML` `WorkBuddy Skill` · [仓库](https://github.com/Gaoxiansheng/code-spec-map) · [README](https://github.com/Gaoxiansheng/code-spec-map#readme)

---

### 4️⃣ ZenTao Bug Workflow — 给 AI 一个 Bug 号，它自己修完并提 MR

> 给 AI 一个禅道 Bug 号，它自己拉单、看图和备注、对照需求、分析根因、建分支、写代码、提 MR、回写禅道并清理现场——**完整闭环**，而非「读一下描述给个改法」。

**我解决了什么**：把散落在 bug 描述、备注、截图、需求文档里的证据串起来，在隔离环境里安全修复，并让人始终在回路里。

**技术亮点**
- **强制证据链**：必须打开描述与备注里的图片、交叉验证需求与当前代码，不偏信 bug 单结论
- **方案门禁**：输出「原因 / 方案 / 影响面 / 数据修复 / 验证计划 / 风险」后停下等确认，回复「落代码」才动手
- **隔离修复**：每个 bug、每个目标分支独立 worktree，分支矩阵写死在规则里，多 bug 并行不串台
- **人始终在回路**：生产库只给 SQL 不直连，敏感信息写入前强制脱敏，终态只到 `resolved`
- **凭据不落盘**：账号 / 密码 / Token 全走环境变量，自包含零外部依赖

**面向谁**：使用禅道 + GitLab 的研发团队，想把 AI 真正纳入 bug 修复流程而非停留在问答的工程负责人。

`Python` `禅道 API` `GitLab MR` `Skill` `worktree 隔离` · [仓库](https://github.com/Gaoxiansheng/zentao-bug-workflow) · [README](https://github.com/Gaoxiansheng/zentao-bug-workflow#readme)

---

### 5️⃣ springboot-commons — 下载即用的 Spring Boot 脚手架

> 早期工程沉淀：**4 ★ / 2 fork**。可直接作为 jar 引用的插拔式工程，根据 POJO 自动封装 CRUD（支持批量），无需生成 Mapper 文件，开发者只调用即可。

**我解决了什么**：解重复造轮子的烦恼——集成 MyBatis、PageHelper、全局异常处理、跨域、标准 RESTful、Redis、AOP 日志、Swagger、JPA 等，下载即用无需解决 jar 冲突。

**面向谁**：需要快速起项目的中小团队与 Spring Boot 学习者。（这也是我工程化思维的起点。）

`Java 8` `Spring Boot 2.1` `MyBatis` `Redis` `PageHelper` · [仓库](https://github.com/Gaoxiansheng/springboot-commons) · [README](https://github.com/Gaoxiansheng/springboot-commons#readme)

---

## 💡 我的工程方法论

这些原则贯穿上面每一个项目，是我希望面试官看到的东西：

| 原则 | 具体体现 |
|:---|:---|
| **架构先于编码** | DDD 七模块、端口与适配器、统一中间模型——先划清边界再写实现 |
| **安全默认** | 环回监听、密钥环境变量、权限四分模型、审计前置、凭据不落盘 |
| **可观测可追溯** | 全量请求日志、三泳道轨迹时间线、Session log / 验证报告导出 |
| **质量门禁** | 契约校验 + 静态校验 + 真浏览器渲染验收，零错误才交付 |
| **面向真实用户** | 每个项目都写清「解决什么痛点 / 面向谁」，配可运行示例与截图 |
| **文档即产品** | 每个仓库都有结构完整、图文并茂的中文 README |

---

## 🛠️ 技术栈

<div align="center">

| 方向 | 技术 |
|:---|:---|
| **语言与框架** | Java 17/8 · Spring Boot 3.3/2.1 · Python · Node.js 22 |
| **架构** | DDD · 端口与适配器 · 插件化（SPI/ClassLoader）· ReAct 状态机 |
| **数据与存储** | MySQL · H2 · MyBatis · Flyway · 追加式事件存储 |
| **协议与集成** | OpenAI / Anthropic / Gemini 协议 · SSE · MCP · A2A · REST |
| **前端与可视化** | 原生 HTML/CSS/JS（零构建）· Mermaid · CDP 真渲染 |
| **工程化** | Maven 多模块 · Docker · Gitleaks 密钥扫描 · 架构测试 |

</div>

---

## 📫 联系我

- **GitHub**：[@Gaoxiansheng](https://github.com/Gaoxiansheng)
- 欢迎就 **AI 网关 / Agent 架构 / 工程化** 话题交流，也欢迎 Star ⭐ 与 Issue。

> *「把前沿能力做成稳定系统」——这是我做工程的出发点。*

---

<div align="center">

[![Stars](https://img.shields.io/github/stars/Gaoxiansheng/unigate?style=social&label=UniGate%20Star)](https://github.com/Gaoxiansheng/unigate)
[![Follow](https://img.shields.io/github/followers/Gaoxiansheng?style=social&label=Follow)](https://github.com/Gaoxiansheng)

</div>
