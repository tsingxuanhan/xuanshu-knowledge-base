# 2025-2026 开源 AGI/Agent 框架全景调研报告

完成日期：2026-06-09

---

## 摘要

2025年5月至2026年6月，开源Agent框架生态经历了从"编排工具"到"Agent运行时"的质变。**MCP协议**和**A2A协议**的标准化使Agent间通信从手工胶水代码升级为协议驱动互操作——MCP已实现14,000+服务器、97M月下载量，2026-07-28版本将协议层彻底无状态化；A2A v1.0获150+组织采用、三大云厂商原生集成。**多Agent协作**出现四大范式：Actor模型(AutoGen/MAF)、图状态机(LangGraph)、角色编排(CrewAI/CAMEL)、全栈运行时(Agno)。**记忆系统**进入第三代"记忆即基础设施"阶段，Letta的三层OS式记忆和Mem0的混合存储(向量+图+KV)代表了两种主流路线。**自主规划与推理**方面，CodeAct范式(OpenHands/LangGraph CodeAct)用Python代码替代JSON工具调用，大幅减少LLM交互轮次；CAMEL-AI的OWL在GAIA基准达69.09%成为开源#1。**对xuanshu-agents v3.3.0而言**，最关键的差距在于：(1)缺少MCP/A2A协议接入能力；(2)4-Agent固定角色无法动态发现和扩展；(3)记忆系统仅依赖n-gram TF-IDF而非分层/结构化方案；(4)无CodeAct式的代码执行行动空间；(5)缺少AgentOS式的生产部署层。

---

## 1. 多Agent协作架构的新范式

### 1.1 四大架构范式概览

2025-2026年的多Agent框架已分化为四种鲜明的架构哲学，每种哲学解决不同维度的问题。

![开源Agent框架架构对比：四大范式](https://www.coze.cn/s/bkYcu_o6sVY/)

**Actor模型**以AutoGen v0.4和Microsoft Agent Framework为代表，将每个Agent视为独立Actor，通过异步消息传递通信。Core层实现AgentRuntime消息路由，AgentChat层提供高级任务驱动API，Extensions层集成第三方工具。2025年1月发布的AutoGen v0.4完成了从同步阻塞到异步事件驱动的架构革命，借鉴了分布式系统的Actor模型实现真正的并发能力、可观测性注入和分布式就绪 [(aiwiki.ai)](https://aiwiki.ai/wiki/autogen)。2025年10月，微软宣布将AutoGen与Semantic Kernel合并为Microsoft Agent Framework (MAF)，2026年4月3日MAF 1.0 GA，包含5种稳定编排模式(sequential/concurrent/handoff/group chat/Magentic-One)、7个模型提供商和内建MCP+A2A支持 [(byteiota.com)](https://byteiota.com/microsoft-agent-framework-1-0-autogen-semantic-kernel/)。

**图状态机**以LangGraph为代表，将Agent工作流建模为有向图，每个节点是一个动作，每条边是一个条件转换。LangGraph的核心优势是"外科手术级"行为控制——开发者可以精确声明"如果搜索工具连续3次失败，则中断循环请求人工介入" [(aiwiki.ai)](https://aiwiki.ai/wiki/langgraph)。LangGraph拥有8M+月下载量，Klarna、AppFolio等企业级部署案例。2025年3月，LangGraph发布了CodeAct变体，Agent输出Python源代码而非JSON工具调用，由沙箱执行器运行，支持LangChain/MCP/任意Python可调用对象作为工具注册 [(aiwiki.ai)](https://aiwiki.ai/wiki/langgraph)。

**角色编排**以CrewAI和CAMEL-AI为代表。CrewAI的核心抽象是"角色+任务+团队"——每个Agent有明确角色(研究员/作家/分析师)，任务自动路由到最适合的Agent，框架跟踪依赖、支持并行处理和错误恢复 [(quashbugs.com)](https://quashbugs.com/blog/top-tools-frameworks-building-ai-agents)。CAMEL-AI的Workforce模块实现了分层协调：TaskAgent分解任务→CoordinatorAgent分配Worker→Worker执行，Task channel作为共享通信总线 [(chatforest.com)](https://chatforest.com/reviews/camel-ai-multi-agent-framework/)。CAMEL的OWL项目在GAIA基准达到**69.09%**，成为开源#1，仅以0.61%之差落后于OpenAI Deep Research [(chatforest.com)](https://chatforest.com/reviews/camel-ai-multi-agent-framework/)。

**全栈运行时**以Agno(原PhiData)为代表，将Agent视为一个"组件"而非"函数"——创建Agent时同时配置其记忆(PostgreSQL/S3)、知识库(内置RAG)和防护栏。Agno的AgentOS提供FastAPI REST API + UI层，内置session管理、对话存储和trace，实现从原型到部署的配置变更而非重写 [(shshell.com)](https://www.shshell.com/blog/agno-vs-langchain-vs-crewai-vs-strands-agents)。Agno声称~2μs实例化、3.75KiB/Agent内存开销 [(chatforest.com)](https://chatforest.com/guides/best-ai-agent-frameworks-2026/)。

### 1.2 关键项目详情

| 框架 | GitHub Stars | 许可证 | 语言 | 多Agent模式 | MCP | A2A | 核心差异化 |
|------|-------------|--------|------|------------|-----|-----|-----------|
| **OpenAI Agents SDK** | ~25.9K | MIT | Python | Handoffs/Agents-as-tools | ✓ | ✗ | 轻量+沙箱+Guardrails+100+ LLM |
| **LangGraph** | ~31.2K | MIT | Python | 图状态机+CodeAct | ✓(客户端) | ✗ | 精确控制+检查点+Studio调试 |
| **CrewAI** | ~50.6K | MIT | Python | 角色团队+任务委派 | 有限 | 有限 | 最快上手+角色范式 |
| **Agno** | ~39.8K | MPL-2.0 | Python | Team/Workflow/AgentOS | ✓(双向) | ✗ | 全栈运行时+HITL三层 |
| **CAMEL-AI** | ~16.9K | Apache 2.0 | Python | Workforce+RolePlay | ✓(双向) | ✗ | GAIA #1+OASIS百万模拟 |
| **Microsoft Agent Framework** | ~27.9K | MIT | Python/.NET | 5种模式含Magentic-One | ✓ | ✓(即将) | Azure原生+SK+AutoGen统一 |
| **Google ADK** | ~12.1K | Apache 2.0 | Python | 层级树+<100行代码 | ✓ | ✓ | Gemini原生+Vertex AI集成 |
| **Mastra** | ~23.6K | Apache 2.0 | TypeScript | Agent+Workflow | ✓(双向) | ✗ | TypeScript唯一完整运行时 |

(数据来源: [(chatforest.com)](https://chatforest.com/guides/best-ai-agent-frameworks-2026/) [(spaceo.ai)](https://www.spaceo.ai/blog/ai-agent-frameworks/) [(atomicwork.com)](https://www.atomicwork.com/itsm/best-ai-agent-frameworks))

---

## 2. 向通用AGI演进的框架设计

### 2.1 从工具调用到代码执行：CodeAct范式

2025年最显著的架构演进是**CodeAct范式**的兴起——Agent不再输出结构化JSON工具调用，而是直接输出可执行Python代码。这一范式由Xingyao Wang等人在2024年2月的ICML论文"Executable Code Actions Elicit Better LLM Agents"中提出，2025年在OpenHands和LangGraph CodeAct中落地 [(CSDN)](https://blog.csdn.net/weixin_47364682/article/details/157068729)。

CodeAct的核心洞见在于：将Agent从"文书"角色(生成静态JSON指令)提升为"程序员"角色(生成可执行代码)，让LLM直接利用其预训练阶段积累的编程知识。具体优势包括：

- **统一行动空间**：循环、分支、异常捕获、变量赋值等Python原生语法使Agent能在单段脚本中串联多个工具、缓存中间结果 [(CSDN)](https://blog.csdn.net/weixin_47364682/article/details/157068729)
- **自我调试能力**：错误栈回溯天然成为Agent的自查线索，Agent可立即在局部逻辑中追加修复语句
- **交互效率跃升**：一次代码执行可包含复杂逻辑流程，整体生成成本呈次线性增长

**OpenHands**(原OpenDevin)是CodeAct范式的旗舰实现。作为MIT开源项目，它在ICLR 2025发表，拥有71K+ GitHub stars和440+贡献者。每个会话获得独立Docker沙箱容器，Agent可在沙箱中执行bash命令、编辑文件、浏览网页。SWE-bench Verified达**48.6%**(开源SOTA)，Planning Mode(beta)允许Agent先输出计划等待人工审批再执行 [(irregularpedia.org)](https://irregularpedia.org/ai-ml/openhands/) [(solosoft.dev)](https://www.solosoft.dev/post/openhands-ai-developer-2026/)。

**LangGraph CodeAct**于2025年3月作为独立库发布。与标准工具调用Agent每轮一次工具调用不同，CodeAct Agent可编写一段代码同时调用三个工具、转换输出并返回最终答案，代价是需要沙箱执行环境 [(aiwiki.ai)](https://aiwiki.ai/wiki/langgraph)。

### 2.2 自主科学发现：TeLLAgent双Agent架构

TeLLAgent代表了向AGI演进的另一个方向——**分离策略推理与精确执行**。这一框架采用supervisor-executor双Agent设计：全局规划Agent(DeepSeek-R1)执行迭代CoT推理进行任务分解和动态规划，本地执行Agent(DeepSeek-V3.1)精确调用30个专业工具。通过MCP中介的自纠错循环，系统在失败时能"重新思考"和"恢复" [(RSC Chemical Science)](https://pubs.rsc.org/en/Content/ArticleLanding/2026/SC/D5SC09883A)。

TeLLAgent在多步规划任务中**显著超越GPT-5**，并在有机太阳能电池材料发现中实现了**16.44%功率转换效率**——从一个自然语言查询出发，自主完成了从分子设计到性能预测的端到端工作流，实验验证了AI设计的分子 [(RSC Chemical Science)](https://pubs.rsc.org/en/Content/ArticleLanding/2026/SC/D5SC09883A)。

### 2.3 Anthropic Managed Agents：服务端Agent循环

2026年4月8日，Anthropic发布了**Managed Agents**公开测试版，核心变化是将Agent循环从客户端移至服务端——开发者定义模型、系统提示、工具和MCP服务器，Anthropic负责沙箱、工具编排、多轮执行和SSE流式返回。每个session获得独立沙箱环境，执行最多可配置轮次。定价为标准Claude API token费率+$0.08/session-hour [(botoi.com)](https://botoi.com/blog/claude-managed-agents-mcp-tutorial/)。

Claude Code CLI已发展成熟，支持sub-agents并行执行(通过Task工具spawn)、MCP服务器配置(.claude/mcp.json)，以及7项成本优化策略实现73%降费 [(aibuilderclub.com)](https://www.aibuilderclub.com/blog/claude-code)。

---

## 3. 记忆与知识库系统的最新方案

### 3.1 三代演进：从向量存储到记忆基础设施

Agent记忆系统已经历三代演进 [(CSDN)](https://blog.csdn.net/CSDN_224022/article/details/160593639)：

| 代际 | 时间 | 代表 | 核心理念 | 局限 |
|------|------|------|---------|------|
| 第一代 | 2023-2024 | LangChain Memory, 早期RAG, Mem0 v0 | 对话→向量→检索 | 纯文本片段，无关系/时序 |
| 第二代 | 2024-2025 | Letta/MemGPT, Graphiti/Zep, Generative Agents | 结构化+关系+时序 | 能存能查，但不会学 |
| 第三代 | 2025-2026 | Mem0 Cloud, MCP记忆协议, MemSearch | Memory as a Service | 仍为"结构化笔记本" |

### 3.2 Letta：OS式三层记忆架构

Letta(前身MemGPT，UC Berkeley 2023)的独特定位是"记忆即框架"——在其他框架中记忆是附加模块，在Letta中记忆就是框架本身 [(chatforest.com)](https://chatforest.com/reviews/letta-memgpt-stateful-agent-framework/)。

三层记忆架构借鉴操作系统设计：

| 层级 | 类比 | 说明 | 操作 |
|------|------|------|------|
| **Core Memory** | RAM | `<memory_blocks>` XML标签直接渲染到LLM提示词，每轮可见 | `core_memory_append`/`core_memory_replace` |
| **Archival Memory** | 硬盘 | 外部向量存储(pgvector/SQLite/Pinecone)，按需检索 | `archival_memory_search`/`archival_memory_insert` |
| **Recall Memory** | SSD | 对话历史完整日志，可搜索 | `recall_memory_search` |

v0.16.7移除了block大小限制，扩展至128K token上下文窗口。9种Agent类型中最引人注目的是**sleeptime_agent**——在空闲时运行后台计算，重组记忆、从最近交互中学习，在AIME/GSM数学推理基准上显示了可测量的改进 [(chatforest.com)](https://chatforest.com/reviews/letta-memgpt-stateful-agent-framework/)。9种工具规则类型(InitToolRule/TerminalToolRule/ConditionalToolRule等)提供确定性Agent行为控制 [(chatforest.com)](https://chatforest.com/reviews/letta-memgpt-stateful-agent-framework/)。

### 3.3 Mem0：混合存储+企业级服务

Mem0以~51.8K GitHub stars和$24M Series A(2025)成为最广泛采用的记忆方案。它使用混合存储：向量嵌入(语义相似性)+属性图(实体关系)+KV层(结构化事实)。写入时自动提取事实、去重、跨三层存储。被**AWS选为Agent SDK独家记忆提供商** [(awesomeagents.ai)](https://awesomeagents.ai/tools/best-ai-agent-memory-frameworks-2026/)。

图层仅在Pro($249/mo)及以上可用。LongMemEval基准49.0%，低于Zep的63.8%，但生态系统最大。SOC 2 Type II认证使其适合合规要求场景 [(awesomeagents.ai)](https://awesomeagents.ai/tools/best-ai-agent-memory-frameworks-2026/)。

### 3.4 Hindsight vs MemPalace：检索策略的对决

2026年4月出现的两个记忆系统代表了检索策略的根本分歧 [(vectorize.io)](https://vectorize.io/articles/mempalace-vs-hindsight)：

- **MemPalace**(19.5K stars)：逐字存储+ChromaDB单策略检索，Method of Loci隐喻。简单但不可扩展——启用Palace特性时准确率反而下降
- **Hindsight**(Vectorize)：结构化提取+知识图谱+TEMPR四策略检索(语义搜索/BM25关键词/图遍历/时间推理)，RRF融合+交叉编码器重排。BEAM 10M token基准达**64.1%**(SOTA)

### 3.5 MCP成为记忆总线

2026年，MCP正从"工具调用协议"演变为"记忆总线"——13/17个Agent上下文层工具已原生支持MCP。这使记忆系统从框架绑定变为协议解耦：任何MCP兼容的Agent都能接入任何MCP兼容的记忆服务 [(atlan.com)](https://atlan.com/know/ai-agent/agent-context-layer-tools/)。

---

## 4. 工具调用/MCP协议的新进展

### 4.1 MCP协议演进：从有状态到无状态

MCP(Model Context Protocol)由Anthropic于2024年11月25日发布，后捐赠给Linux基金会AI Agent Foundation(AAIF)进行中立治理。协议经历了三个关键版本 [(blog.modelcontextprotocol.io)](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/) [(developersdigest.tech)](https://developersdigest.tech/blog/what-is-model-context-protocol-2026-primer)：

| 版本 | 日期 | 核心变更 |
|------|------|---------|
| 2024-11-05 | 初始发布 | JSON-RPC 2.0 + stdio + HTTP+SSE |
| 2025-03-26 | Streamable HTTP引入 | 替代SSE，支持session+可恢复流 |
| 2025-11-25 | 稳定版 | 四种传输(stdio/SSE[弃用]/Streamable HTTP/Stateless HTTP) |
| 2026-07-28 (RC) | **协议层无状态化** | 移除initialize握手+Mcp-Session-Id，新增Extensions/Tasks/MCP Apps |

**2026-07-28版本是自发布以来最大的修订**，核心变更为：

1. **协议层无状态化**：移除`initialize`/`initialized`握手和`Mcp-Session-Id`，任何请求可路由到任何服务实例，无需粘性会话或共享session存储
2. **Extensions框架**：新能力(如Tasks/MCP Apps)可作为opt-in扩展发布，不必进入核心规范
3. **Tasks扩展**：支持长期运行工作
4. **MCP Apps**：服务端渲染UI
5. **授权加固**：更紧密对齐OAuth和OpenID Connect
6. **正式deprecation政策**：每个特性有Active→Deprecated→Removed生命周期，至少12个月过渡期

[(blog.modelcontextprotocol.io)](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/)

### 4.2 A2A协议：Agent间互操作标准

A2A (Agent-to-Agent) 协议由Google于2025年4月在Cloud Next发布，2025年6月捐赠给Linux基金会，2026年3月发布v1.0。它解决的是MCP未覆盖的维度——**Agent之间如何发现、协商和协作** [(agentica.wiki)](https://agentica.wiki/articles/agent2agent-a2a-protocol)。

A2A的三层架构：

| 层 | 内容 | 说明 |
|----|------|------|
| **Layer 1: Canonical Data Model** | Task/Message/Agent Card/Part/Artifact/Extension | Protocol Buffer消息 |
| **Layer 2: Abstract Operations** | Send Message/Stream Message/Get Task/List Tasks/Cancel Task/Get Agent Card | 所有A2A Agent必须支持 |
| **Layer 3: Protocol Bindings** | JSON-RPC 2.0 over HTTP / gRPC / HTTP-REST / 自定义 | 具体协议映射 |

核心设计原则是**不透明执行**——两个Agent不共享内部记忆、推理轨迹或专有提示模板，只通过公开契约(Agent Card能力声明 + JSON-RPC调用面 + Task对象)协作 [(josenobile.co)](https://josenobile.co/guides/a2a-protocol/)。

截至2026年4月，A2A生态数据：
- **150+组织**采用(AWS/Microsoft/Google/Salesforce/SAP/Cisco/Adobe)
- **22,000+ GitHub stars**
- **5个官方SDK**(Python/Go/JS/Java/.NET)
- **3大云原生支持**：Azure AI Foundry + AWS Bedrock AgentCore + Google Vertex AI Agent Engine
- IBM ACP已合并入A2A规范 [(josenobile.co)](https://josenobile.co/guides/a2a-protocol/)

### 4.3 MCP+A2A双协议架构

2026年的生产部署典型架构是**MCP+A2A双协议**：MCP将工具接入每个单独Agent，A2A连接Agent彼此。一个Agent系统可能同时使用两者——MCP调用外部工具，A2A与其他框架的Agent协调 [(josenobile.co)](https://josenobile.co/guides/a2a-protocol/)。

---

## 5. 自主规划与推理能力的突破

### 5.1 推理Agent的兴起

Reasoning Agent代表了AI决策的下一个进化——从模式匹配到真正的逻辑思维。根据IBM 2025年分析，Agent的关键差异化在于**规划、推理、使用工具和在速度与规模上执行任务**的能力 [(ruh.ai)](https://www.ruh.ai/blogs/reasoning-agents)。

推理Agent的架构包含五层：
- **感知层**：多模态数据输入
- **推理引擎**：多步推理和逻辑推断
- **记忆系统**：短期+长期上下文感知
- **行动模块**：决策执行
- **反馈循环**：结果监控和持续改进 [(ruh.ai)](https://www.ruh.ai/blogs/reasoning-agents)

### 5.2 CAMEL-AI OWL：开源GAIA基准#1

OWL(Optimized Workforce Learning)基于CAMEL-AI框架，在GAIA基准达到**69.09%**——这是首个开源系统超越OpenAI Deep Research(69.70%)的结果。GAIA测试真实世界的多步推理、工具使用和网络研究能力 [(chatforest.com)](https://chatforest.com/reviews/camel-ai-multi-agent-framework/)。

OWL的Workforce增强变体得分更高，其关键能力包括：动态Agent交互、增量知识图谱记忆(支持版本回溯)、CRAB跨平台操作系统通用Agent。与OpenManus对比：OWL单任务平均8万tokens vs OpenManus峰值24万tokens，效率优势明显 [(SourceForge)](https://sourceforge.net/directory/ai-agent-frameworks/bsd/)。

### 5.3 Magentic-One：通用多Agent系统

Magentic-One由Microsoft Research于2024年底发布，是AutoGen上的参考多Agent系统，用于通用Web和文件任务。它采用**Orchestrator + 4个专业Agent**(WebSurfer/FileSurfer/Coder/ComputerAgent)的模式，Orchestrator维护Task Ledger跟踪进度和计划 [(aiwiki.ai)](https://aiwiki.ai/wiki/autogen)。2026年，Magentic-One已更新为与Microsoft Agent Framework兼容，作为MAF的一等编排选项 [(byteiota.com)](https://byteiota.com/microsoft-agent-framework-1-0-autogen-semantic-kernel/)。

### 5.4 仿生记忆与"做梦"机制

2026年涌现了一批仿生记忆论文，代表向AGI推理演进的新方向：
- **D-MEM**：多巴胺门控机制决定哪些记忆值得巩固
- **CraniMem**：直接模拟大脑解剖结构设计多阶段记忆
- **Oblivion**：让Agent自适应管理自己的遗忘过程
- **Letta sleeptime_agent**：空闲时运行后台计算("做梦")，重组记忆和学习 [(CSDN)](https://blog.csdn.net/CSDN_224022/article/details/160593639) [(chatforest.com)](https://chatforest.com/reviews/letta-memgpt-stateful-agent-framework/)

---

## 6. 与xuanshu-agents v3.3.0的差异对比

### 6.1 架构对比总览

| 维度 | xuanshu-agents v3.3.0 | 2025-2026 主流方案 | 差距等级 |
|------|----------------------|-------------------|---------|
| **Agent角色** | 4-Agent固定(矿工/试金/铸师/匠人) | 动态发现+动态创建Worker | 🔴 重大 |
| **协议** | 无MCP/A2A | MCP+A2A双协议标准 | 🔴 重大 |
| **记忆** | NGramTFIDF + SlotMemory | 三层OS式/混合存储/知识图谱 | 🔴 重大 |
| **行动空间** | JSON工具调用 | CodeAct(Python代码执行) | 🟡 中等 |
| **编排** | 固定4-Agent流程 | 图状态机/Actor/角色/全栈4种范式 | 🟡 中等 |
| **部署** | 本地Python脚本 | AgentOS/沙箱/云原生 | 🔴 重大 |
| **A2A能力发现** | find_agent_by_capability(内部) | Agent Card标准协议(跨框架) | 🔴 重大 |
| **HITL** | chat_with_review | 三层HITL(工具/工作流/审批) | 🟡 中等 |
| **推理** | ReAct单模式 | ReAct+CoT+CodeAct+sleeptime多模式 | 🟡 中等 |
| **可观测性** | 基础日志 | OpenTelemetry+trace+checkpoint | 🟡 中等 |

### 6.2 关键差距分析

**差距1：协议层缺失**。xuanshu-agents的`find_agent_by_capability`和`handoff_to`是内部API，无法与外部框架的Agent互操作。在A2A v1.0已获150+组织采用、三大云原生支持的背景下，这意味着xuanshu-agents的Agent是"孤岛"。MCP的缺失更直接——无法接入14,000+现成MCP服务器(数据库/文件系统/API网关等)，每个工具集成都需要手写适配器。

**差距2：记忆架构落后一代**。NGramTFIDF + hybrid_retrieve(RRF融合) + SlotMemory + 冲突检测的方案大致相当于第一代(2023-2024)向量记忆水平。Letta的三层OS式记忆和Mem0的混合存储(向量+图+KV)已是行业标配。xuanshu-agents缺少：(a)结构化事实提取和实体关系追踪；(b)时间推理(事实的valid_at/invalid_at)；(c)Agent自主记忆管理(决定什么值得记住/总结/归档)；(d)跨session持久化和sleeptime后台处理。

**差距3：固定4-Agent角色 vs 动态Agent生态**。xuanshu-agents的矿工/试金/铸师/匠人四角色是编译时确定的，无法根据任务动态创建或发现新Agent。CAMEL-AI的Coordinator Agent可根据需要创建新的Worker；A2A协议允许Agent运行时发现其他框架的Agent能力。向AGI演进需要Agent能自主决定需要什么能力并动态获取。

**差距4：缺少CodeAct行动空间**。xuanshu-agents的工具调用仍是传统JSON模式——一个调用对应一次工具执行。CodeAct范式允许Agent在单段代码中组合多个工具、缓存中间结果、实现循环和异常处理，这在复杂任务中显著减少LLM交互轮次和成本。

**差距5：生产部署层缺失**。xuanshu-agents运行在本地Python环境中，缺少沙箱隔离、REST API服务化、session持久化、可观测性基础设施。Agno的AgentOS、OpenHands的Docker沙箱、OpenAI Agents SDK的SandboxAgent都提供了生产级部署方案。

### 6.3 升级建议优先级

| 优先级 | 升级项 | 预期收益 | 参考实现 |
|--------|--------|---------|---------|
| **P0** | 接入MCP协议 | 解锁14K+工具生态，工具集成成本降10x | Agno MCPTools / OpenAI Agents SDK |
| **P0** | 分层记忆架构 | 长期记忆+事实结构化+Agent自管理 | Letta三层 / Mem0混合存储 |
| **P1** | 接入A2A协议 | 跨框架Agent协作，参与A2A生态 | Google ADK / MAF A2A支持 |
| **P1** | CodeAct行动空间 | 复杂任务效率提升，LLM调用轮次减少 | LangGraph CodeAct / OpenHands |
| **P2** | AgentOS部署层 | 沙箱隔离+REST API+可观测性 | Agno AgentOS / OpenHands Docker |
| **P2** | 动态Agent创建 | 根据任务动态创建Worker | CAMEL Workforce CoordinatorAgent |
| **P3** | Sleeptime计算 | 空闲时记忆整理和学习 | Letta sleeptime_agent |
| **P3** | 三层HITL | 工具级/工作流级/审批级人机协作 | Agno requires_confirmation + @approval |

---

## 7. 结论

2025-2026年开源Agent框架的核心趋势是**协议标准化**和**架构分层化**。MCP和A2A两个互补协议正在成为Agent基础设施的"TCP/IP"——MCP解决Agent与资源的连接，A2A解决Agent之间的协作。框架本身正在分化为"编排层"(LangGraph/CrewAI)、"运行时"(Agno/AgentOS)和"记忆层"(Letta/Mem0)三个独立关注点，最佳实践是组合使用而非单一框架。

xuanshu-agents v3.3.0的设计理念(4-Agent协作+RRF检索+SlotMemory)在2024年是合理的，但在2026年面临三重差距：协议层缺失(MCP/A2A)、记忆架构落后一代、生产部署能力不足。最紧迫的升级是**接入MCP协议**和**升级记忆架构**——前者是"接入生态"的必要条件，后者是"长期运行"的基础能力。CodeAct和A2A是中期方向，AgentOS和动态Agent创建是长期演进目标。

**底线判断**：如果xuanshu-agents不在3-6个月内接入MCP和升级记忆架构，它将无法与任何主流框架互操作，也无法支持需要长期记忆的复杂任务场景，最终将被边缘化。协议标准化正在以比预期更快的速度收敛——不跟进意味着退出。

---

*本报告中所有事实陈述均基于搜索结果，未经验证的声明已标注[INFO_GAP]。完整证据链见 `AGI_Agent_Framework_2025-2026_evidence.md`。*
