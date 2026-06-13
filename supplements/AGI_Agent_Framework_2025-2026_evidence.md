# AGI/Agent 开源框架调研 Evidence File
## 调研时间范围: 2025年5月 - 2026年6月
## 生成日期: 2026-06-09

---

### E1: OpenAI Agents SDK
**Claim**: OpenAI Agents SDK (openai-agents) 是 OpenAI 于 2025年3月发布的生产级多Agent工作流框架，替代实验性 Swarm 框架，支持100+ LLM、内置 tracing、Guardrails、Sessions、MCP工具调用、沙箱执行。
**Source**: PyPI openai-agents 0.17.0 / CSDN博客 / aimadetools.com
**URL**: https://pypi.org/project/openai-agents/0.17.0/
**Date**: 2026-05-08 (PyPI), 2026-04-16 (setup guide)
**Excerpt**: "The OpenAI Agents SDK is a lightweight yet powerful framework for building multi-agent workflows. It is provider-agnostic, supporting the OpenAI Responses and Chat Completions APIs, as well as 100+ other LLMs."
**Context**: 2026年4月更新增加了沙箱执行(SandboxAgent)、前端模型Harness、长时任务支持。支持Docker/Cloudflare/Modal/E2B/Vercel/Temporal沙箱后端。
**Confidence**: HIGH

---

### E2: Google A2A Protocol v1.0
**Claim**: A2A (Agent-to-Agent) 协议由 Google 于 2025年4月发布，2026年3月发布v1.0，捐赠给Linux基金会。GitHub 22k+ stars，150+ 组织采用，5个官方SDK(Python/Go/JS/Java/.NET)。定义 Agent Card/Task/Message/Artifact 四大核心概念。
**Source**: agentica.wiki / josenobile.co / Google Codelabs
**URL**: https://agentica.wiki/articles/agent2agent-a2a-protocol
**Date**: 2026-04-22 (agentica), 2026-04-16 (josenobile)
**Excerpt**: "A2A enables AI agents built on diverse frameworks, by different vendors, and running on separate infrastructure to discover each other's capabilities, negotiate collaboration modalities, and coordinate on shared tasks — without exposing their internal state, memory, or tool implementations."
**Context**: A2A与MCP互补：MCP解决agent-to-resource，A2A解决agent-to-agent。Azure AI Foundry, AWS Bedrock AgentCore, Salesforce, SAP, ServiceNow已集成。IBM ACP合并入A2A。v1.2引入签名Agent Card加密域验证。
**Confidence**: HIGH

---

### E3: MCP Model Context Protocol 2026-07-28 RC
**Claim**: MCP协议自2024-11-25发布后，2025-03-26引入Streamable HTTP，2026-05-21发布2026-07-28版RC，核心变更为：协议层无状态化(stateless)、移除initialize握手和Mcp-Session-Id、新增Extensions框架/Tasks/MCP Apps/授权加固/正式deprecation政策。
**Source**: MCP官方博客
**URL**: https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/
**Date**: 2026-05-21
**Excerpt**: "The headline change is that MCP is now stateless at the protocol layer... The initialize/initialized handshake is removed... The Mcp-Session-Id header and the protocol-level session that came with it are also removed."
**Context**: MCP已捐赠给Linux基金会AI Agent Foundation(AAIF)。14,000+ MCP servers，97M月下载量。四种传输：stdio/SSE(已弃用)/Streamable HTTP/Stateless HTTP。
**Confidence**: HIGH

---

### E4: AutoGen v0.4 → Microsoft Agent Framework
**Claim**: AutoGen v0.4于2025年1月发布，采用异步Actor模型事件驱动架构，分层设计(Core/AgentChat/Extensions)。2025年10月微软宣布AutoGen与Semantic Kernel合并为Microsoft Agent Framework。MAF 1.0于2026年4月3日GA，支持5种编排模式、7个模型提供商、MCP+A2A。
**Source**: aiwiki.ai / byteiota.com / CSDN
**URL**: https://byteiota.com/microsoft-agent-framework-1-0-autogen-semantic-kernel/
**Date**: 2026-05-15 (byteiota), 2026-06-03 (CSDN v0.4解析)
**Excerpt**: "Microsoft Agent Framework 1.0 is now generally available, merging both into a single production-ready SDK for .NET and Python. MCP support ships built-in. Five orchestration patterns are stable."
**Context**: AutoGen进入维护模式。社区fork为AG2继续开发。MAF含sequential/concurrent/handoff/group chat/Magentic-One五种模式。KPMG已采用。
**Confidence**: HIGH

---

### E5: CAMEL-AI / OWL / Eigent
**Claim**: CAMEL-AI (NeurIPS 2023) v0.2.90，~16.9K stars，Apache 2.0。Workforce模块实现TaskAgent→CoordinatorAgent→Worker分层协调。OWL项目在GAIA基准达到69.09%(开源#1)。Eigent是OWL团队2026年4月开源的多Agent并行协作工具，支持200+ MCP工具。
**Source**: chatforest.com / ai-damn.com / HuggingFace
**URL**: https://chatforest.com/reviews/camel-ai-multi-agent-framework/
**Date**: 2026-05-07 (chatforest), 2026-04-13 (ai-damn Eigent)
**Excerpt**: "OWL is a CAMEL-based multi-agent system that scored 69.09% on the GAIA benchmark — the first open-source system to exceed OpenAI Deep Research (69.70%)."
**Context**: CAMEL支持40+ LLM、MCP双向(客户端+服务端暴露)、OASIS百万级社会模拟、合成数据生成。Eigent支持任务间并行/子任务并行/工具调用并行。
**Confidence**: HIGH

---

### E6: Letta (MemGPT) 三层记忆架构
**Claim**: Letta前身MemGPT(UC Berkeley 2023)，~21.7K GitHub stars，Apache 2.0。三层记忆：Core Memory(主存/XML标签内存块)、Archival Memory(长期向量存储)、Recall Memory(对话历史)。Agent自主管理记忆。9种Agent类型含sleeptime_agent(后台"做梦"处理)。
**Source**: chatforest.com / sureprompts.com / evermind.ai
**URL**: https://chatforest.com/reviews/letta-memgpt-stateful-agent-framework/
**Date**: 2026-05-06 (chatforest), 2026-05-04 (sureprompts)
**Excerpt**: "In every other framework reviewed here — LangGraph, CrewAI, LlamaIndex Agents, Haystack — memory is something you add. In Letta, memory is the framework."
**Context**: v0.16.7移除block大小限制，扩展至128K token上下文窗口。9种工具规则类型(InitToolRule/TerminalToolRule/ConditionalToolRule等)提供确定性控制。Sleeptime agent在空闲时运行后台计算。
**Confidence**: HIGH

---

### E7: Mem0 记忆服务
**Claim**: Mem0 ~51.8K GitHub stars，$24M Series A(2025)。混合存储(向量+属性图+KV)，SOC 2 Type II认证，AWS Agent SDK独家记忆提供商。LongMemEval 49.0%。
**Source**: awesomeagents.ai / atlan.com
**URL**: https://awesomeagents.ai/tools/best-ai-agent-memory-frameworks-2026/
**Date**: 2026-05-06
**Excerpt**: "Mem0 is the best general-purpose pick: largest ecosystem, managed cloud, free tier to start, $249/mo Pro for graph features"
**Context**: 图层仅在Pro及以上可用。三层：Hobby(免费)/Starter($19)/Pro($249)。被AWS选为Agent SDK独家记忆提供商。
**Confidence**: HIGH

---

### E8: Google ADK (Agent Development Kit)
**Claim**: Google ADK ~12.1K GitHub stars，Apache 2.0。原生Gemini/Vertex AI集成，A2A+MCP双重协议支持，层级组合，最小代码(<100行)开发Agent。
**Source**: spaceo.ai / atomicwork.com
**URL**: https://www.spaceo.ai/blog/ai-agent-frameworks/
**Date**: 2026-04-22
**Excerpt**: "Google ADK provides a modular framework with native Gemini and Vertex AI integration for autonomous agent development. Multi-agent orchestration and A2A protocol support enable complex autonomous agent relationships."
**Context**: 每周发布节奏。Azure/Foundry/AWS Bedrock原生A2A支持。Vertex AI Agent Engine集成。目前社区较小，第三方集成有限。
**Confidence**: MEDIUM

---

### E9: Agno (原PhiData) 框架
**Claim**: Agno ~39.8K GitHub stars，MPL-2.0。全栈Agent运行时，支持23+ LLM、多模态、Team/Workflow/AgentOS部署层。双向MCP(客户端+服务端)。~2μs实例化/3.75KiB每Agent内存。
**Source**: chatforest.com / agno.com / shshell.com
**URL**: https://chatforest.com/reviews/camel-ai-multi-agent-framework/
**Date**: 2026-05-07 (chatforest), 2026-04-23 (agno HITL)
**Excerpt**: "Agno has carved out a unique position by focusing on what it calls 'agentic software.' While other frameworks focus on the thought process of the agent, Agno focuses on the stack required to run that thought process in a multi-tenant, production environment."
**Context**: AgentOS提供FastAPI REST API + UI，内置session管理、对话存储、trace。Human-in-the-loop三层：工具级/工作流级/审批级。requires_confirmation_tools用于MCP HITL。
**Confidence**: HIGH

---

### E10: LangGraph + CodeAct
**Claim**: LangGraph ~31.2K stars，MIT。有向图状态机编排，CodeAct变体于2025年3月发布，Agent输出Python代码而非JSON工具调用，沙箱执行器运行。LangGraph Studio可视化调试。
**Source**: aiwiki.ai / chatforest.com
**URL**: https://aiwiki.ai/wiki/langgraph
**Date**: 2026-05-08
**Excerpt**: "LangGraph CodeAct, released in March 2025, is a separate library that implements the CodeAct architecture... Instead of asking the model to emit structured tool calls in JSON, a CodeAct agent emits Python source code, which a sandboxed executor runs against a registry of tools exposed as Python functions."
**Context**: 8M+月下载量。Klarna/AppFolio企业案例。LangSmith提供监控/tracing。
**Confidence**: HIGH

---

### E11: OpenHands CodeAct Agent
**Claim**: OpenHands (原OpenDevin) MIT开源，71K+ GitHub stars，ICLR 2025发表。CodeAct范式：Agent输出Python代码执行，Docker沙箱隔离。SWE-bench Verified 48.6%(开源SOTA)。支持MCP、Planning Mode、多LLM。
**Source**: irregularpedia.org / solosoft.dev / CSDN
**URL**: https://irregularpedia.org/ai-ml/openhands/
**Date**: 2026-04-21 (irregularpedia), 2026-05-03 (solosoft)
**Excerpt**: "OpenHands is a web-based autonomous coding agent... ICLR 2025 and has 65k+ GitHub stars with 440+ contributors."
**Context**: 每个会话独立Docker容器。440+贡献者。SWE-bench 48.6%(开源最高)，Claude Code Opus达80.8%(闭源最高)。Planning Mode Beta防止自主行为失控。
**Confidence**: HIGH

---

### E12: Anthropic Claude Managed Agents + MCP生态
**Claim**: Anthropic于2026年4月8日发布Managed Agents公开测试版，服务端运行Agent循环、沙箱、多轮执行。Claude Code CLI(2024-2026成熟)支持sub-agents并行执行。MCP连接器49+工具。
**Source**: botoi.com / aibuilderclub.com / claudeapi.com
**URL**: https://botoi.com/blog/claude-managed-agents-mcp-tutorial/
**Date**: 2026-04-11 (botoi), 2026-05-07 (aibuilderclub)
**Excerpt**: "Managed Agents launched in public beta on April 8, 2026. The core idea: Anthropic runs the agent loop server-side. You define the model, system prompt, tools, and MCP servers. Anthropic handles sandboxing, tool orchestration, multi-turn execution, and streaming."
**Context**: Claude Code默认Sonnet 4.5，sub-agents通过Task工具spawn。MCP服务器配置在.claude/mcp.json。Thomson Reuters法律数据集成为CoCounsel Legal重建在Claude Agent SDK上。
**Confidence**: HIGH

---

### E13: MemPalace vs Hindsight 记忆系统对比
**Claim**: MemPalace(2026年4月)19.5K stars，逐字存储+ChromaDB，Method of Loci隐喻。Hindsight(Vectorize)结构化提取+知识图谱+TEMPR四策略检索。Hindsight在BEAM 10M token基准达64.1%(SOTA)。
**Source**: vectorize.io
**URL**: https://vectorize.io/articles/mempalace-vs-hindsight
**Date**: 2026-04-12
**Excerpt**: "Hindsight scored 64.1% at the 10M tier, 58% ahead of the next-best system (Honcho at 40.6%). MemPalace has no published results at this scale because its retrieve-all approach can't operate there."
**Context**: MemPalace在启用Palace特性时反而准确率下降(89.4%→回归)。LongMemEval对比：MemPalace 96.6%(raw)/100%(hybrid) vs Hindsight 91.4%，但方法论不同(小语料vs全系统)。
**Confidence**: MEDIUM

---

### E14: Agent记忆技术三代演进
**Claim**: 2026年Agent Memory已演进至第三代"记忆即基础设施"。第一代(2023-2024)向量记忆(LangChain Memory/早期RAG)，第二代(2024-2025)结构化记忆(MemGPT/Letta/Graphiti/Zep)，第三代(2025-2026)Memory as a Service(Mem0 Cloud/MCP记忆协议/MemSearch)。仿生记忆论文涌现：D-MEM多巴胺门控/CraniMem大脑解剖模拟/Oblivion自适应遗忘。
**Source**: CSDN / atlan.com
**URL**: https://blog.csdn.net/CSDN_224022/article/details/160593639
**Date**: 2026-06-07
**Excerpt**: "当前所有 Agent Memory 方案，本质上都是'结构化笔记本'——能存、能查，但不会学。从笔记本到认知系统，中间还隔着一代人的距离。"
**Context**: MCP成为记忆总线(14K+ servers, 97M月下载)。Zep停掉社区版转云服务。Mem0获$24M融资。中国生态"重RAG轻Memory"。
**Confidence**: MEDIUM

---

### E15: TeLLAgent 双Agent科学发现框架
**Claim**: TeLLAgent是supervisor-executor双Agent框架，全局规划Agent(DeepSeek-R1)迭代CoT推理+本地执行Agent(DeepSeek-V3.1)调用30个专业工具，通过MCP自纠错循环。在多步规划任务中超越GPT-5，在有机太阳能电池材料发现中实现16.44%转换效率。
**Source**: Royal Society of Chemistry - Chemical Science
**URL**: https://pubs.rsc.org/en/Content/ArticleLanding/2026/SC/D5SC09883A
**Date**: 2026-05-22
**Excerpt**: "TeLLAgent, a novel supervisor-executor dual-agent framework that explicitly separates strategic reasoning from precise tool operation... significantly outperformed GPT-5 and existing agent frameworks."
**Context**: 发表于Chemical Science (Edge Article)。2025年12月提交，2026年5月接受。
**Confidence**: HIGH

---

### E16: Mastra TypeScript Agent框架
**Claim**: Mastra ~23.6K GitHub stars，Apache 2.0，TypeScript全栈Agent框架，双向MCP支持，从原型到生产一体化。
**Source**: chatforest.com
**URL**: https://chatforest.com/guides/best-ai-agent-frameworks-2026/
**Date**: 2026-05-07
**Excerpt**: "Mastra brought the full Python agent feature set to TypeScript."
**Context**: TypeScript生态唯一的完整Agent运行时。
**Confidence**: MEDIUM
