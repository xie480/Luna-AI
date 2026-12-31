<div align="center">

<h1 align="center">Luna AI</h1>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

**本地优先的全栈 AI 桌面助理**

陪伴式人格 · 长期记忆 · 智能规划 · 可恢复任务执行

[核心功能](#核心功能) · [系统架构](#系统架构) · [技术栈](#技术栈) · [项目结构](#项目结构)

</div>

Luna 将日常对话、知识检索和复杂任务执行集成在同一个桌面助理中。系统采用 **Goal-Stable / Plan-Mutable** 架构，锁定用户的全局目标，再根据实际执行结果调整局部计划。任务进度、工具调用、审批和记忆更新均由后端统一管理。

## 界面预览

<p align="center">
  <img src="asset/9.jpg" alt="Luna AI 桌面助理界面" width="100%" />
</p>

<p align="center">
  <img src="asset/2.jpg" alt="Luna AI 界面截图 1" width="49%" />
  <img src="asset/1.jpg" alt="Luna AI 界面截图 2" width="49%" />
</p>
<p align="center">
  <img src="asset/3.jpg" alt="Luna AI 界面截图 3" width="49%" />
  <img src="asset/4.jpg" alt="Luna AI 界面截图 4" width="49%" />
</p>
<p align="center">
  <img src="asset/5.jpg" alt="Luna AI 界面截图 5" width="49%" />
  <img src="asset/6.jpg" alt="Luna AI 界面截图 6" width="49%" />
</p>

## 核心功能

### 四种交互模式

根据需要在日常交流与复杂任务执行之间切换。

| 模式 | 适用场景 |
| --- | --- |
| **Daily Chat · 普通对话** | 日常问答、交流与常规知识获取 |
| **Casual Chat · 极速闲聊** | 通过本地或低延迟流式模型进行高频陪伴 |
| **Plan-State-Node · 智能规划** | 将复杂问题拆分为规划、执行和评估阶段，调用知识库与工具完成任务 |
| **Agent Loop · 万能循环** | 持续评估执行结果，在出现失败或偏差时修复局部步骤并重新规划 |

### 智能规划与任务恢复

- 基于 LangGraph 构建由 `Planner`、`StepPlan`、`StepExecutor`、`StateEvaluator`、`PlanReplan` 组成的状态图，按节点依赖安排执行，支持独立步骤并行。
- 全局目标保持稳定，局部计划能够根据工具执行结果重新规划；多 Agent 子任务分发与上下文隔离是系统的协作设计方向。
- 通过 Redis 与 PostgreSQL 保存工作流检查点（Checkpoint），长时任务中断后可从已持久化的执行状态恢复。

### MCP 工具与权限审批

- 接入符合 Model Context Protocol 的本地及远程工具，通过统一工具网关管理调用，并区分 L0–L3 风险级别。
- 对于系统命令、文件修改等需要审批的操作，后端挂起工作流，经 SSE 向桌面端发送确认请求，待用户批准后继续执行。
- 通过 Human-in-the-loop 与审计日志记录审批及执行结果，避免模型直接绕过控制层操作外部资源。

### 知识库检索与长期记忆

- **混合 RAG：** 使用 Qdrant 管理向量数据，支持语义、段落和 Token 等文档切分方式；结合 BM25、Embedding 召回与 Rerank 对检索结果重新排序。
- **分层记忆：** 区分短期工作记忆、情节记忆和持久化长期记忆，记录用户画像、偏好及交互事实。
- **上下文治理：** 对过长的聊天记录与任务日志提取事实摘要，降低历史信息占用的上下文预算。

### Live2D 与语音陪伴

工作状态机 WSM 和情绪状态机 ESM 分别维护任务执行与情绪变化。桌面端通过 Live2D 角色与 TTS 语音表现交互内容，支持视线追踪、口型同步与表情切换。

### 可观测性与审计回放

TraceID 贯穿前后端调用链。通过桌面调试与回放页面查看工作流节点输入输出、工具耗时、Token 消耗和审批记录，便于排查任务执行过程中出现的问题。

## 系统架构

Luna 采用前后端解耦的桌面应用架构。

**交互层 · Electron / React / TypeScript**

负责桌面窗口、流式对话、任务可视化、工具审批和 Live2D 多模态表现。

**智能控制层 · Python / FastAPI**

负责统一模型调用、LangGraph 工作流、状态机、MCP 工具路由、RAG、记忆持久化及审计回放。

**数据层 · PostgreSQL / Redis / Qdrant**

分别用于关系数据和审计记录、运行时状态与检查点，以及向量知识检索。

任务执行链路：

**自然语言理解 → 全局目标 → 分步规划 → 工具执行 → 状态评估 → 局部重规划 → 验收与记忆更新**

## 技术栈

- **桌面端：** Electron、React、TypeScript
- **AI 服务：** Python、FastAPI、LangGraph
- **工具协议：** MCP、SSE
- **数据与检索：** PostgreSQL、Redis、Qdrant、BM25、Embedding、Rerank
- **多模态表现：** Live2D、TTS

## 项目结构

- [`frontend/`](frontend/)：Electron 桌面客户端与 React 交互界面
- [`backend/ai-service/`](backend/ai-service/)：Python AI 智能服务与控制面
- [`frontend/docs/`](frontend/docs/)：前端架构、桌面交互和多模态表现设计
- [`backend/docs/`](backend/docs/)：工作流、记忆、知识库、工具与安全相关设计

## 开发规范

参与开发前，请阅读并遵守 [`agent.md`](agent.md) 中定义的项目规范、协作约束与编码边界。

## 许可证

本项目中 Yilena 拥有相应权利的原创源代码及文档采用 [MIT License](LICENSE)。第三方代码、依赖、模型及其他非原创素材仍适用其各自授权，未核实来源的材料不属于本次 MIT 授权范围。具体范围及例外见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
