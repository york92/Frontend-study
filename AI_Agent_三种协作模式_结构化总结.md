# AI Agent 三种协作模式：Pipeline、Orchestrator、Blackboard

> 结构化收藏版：概念、架构、运行机制、优缺点、适用场景、工程实现与混合模式。

## 1. 总览

三种模式的核心区别，是**控制权、任务分配方式、信息共享方式和自主程度**不同。

-   **管道式（Pipeline /
    Sequential）**：任务沿预设流程逐步传递，前一阶段的结果成为下一阶段输入。
-   **编排式（Orchestrator）**：中心编排器负责拆解、调度、评估和动态决定下一步行动。
-   **白板式（Blackboard / Shared Workspace）**：多个 Agent
    读取并更新共享状态，根据自身能力与当前状态自主决定是否行动。

  维度             Pipeline   Orchestrator        Blackboard
  ---------------- ---------- ------------------- ------------------------
  控制权           流程定义   中心编排器          共享状态与协作规则
  下一步由谁决定   预设流程   Orchestrator        Agent根据状态/规则判断
  执行顺序         预定义     动态                非固定、状态驱动
  通信             阶段交接   Agent向编排器汇报   共享空间读写
  任务分配         静态       动态                自主认领/状态触发
  自主性           低至中     中                  高（设计允许时）
  可预测性         高         中                  相对低
  复杂度           低         中至高              高
  适合             稳定流程   复杂动态任务        开放式、多方持续协作

## 2. Pipeline（管道式 / 顺序协作）

### 2.1 核心概念

Pipeline 是把任务拆成一系列有顺序的阶段。每个 Agent
专注一个步骤，完成后将产物交给下一阶段。

**核心原则：流程决定执行顺序，Agent主要负责阶段内工作。**

### 2.2 结构

``` mermaid
flowchart LR
    U[用户任务] --> A[Research Agent]
    A --> B[Analysis Agent]
    B --> C[Writer Agent]
    C --> D[Reviewer Agent]
    D --> E[最终结果]
```

### 2.3 典型流程

以技术调研与报告生成举例：

1.  Researcher：收集资料、事实、数据、来源。
2.  Analyst：比较方案、分析优劣、识别风险。
3.  Writer：组织结构并生成报告。
4.  Reviewer：检查事实、逻辑、遗漏、质量。

阶段产物可采用文本、JSON、文件、代码或其他结构化格式。

### 2.4 Pipeline不一定是纯直线

也可以增加分支、条件、重试和反馈回路：

``` mermaid
flowchart TD
    A[Research] --> B[Analysis]
    B --> C{充分吗？}
    C -->|否| E[补充研究]
    E --> B
    C -->|是| D[Writing]
    D --> F[Review]
    F --> G{通过吗？}
    G -->|否| D
    G -->|是| H[完成]
```

关键是：这些路线通常在流程设计阶段定义，而不是由一个 Agent
临场自由决定。

### 2.5 工程实现要点

-   Workflow Definition：定义流程、节点、依赖关系。
-   Step/Node：每个处理阶段。
-   Input/Output Contract：阶段间数据约定。
-   Execution State：运行状态、结果、错误。
-   Retry / Timeout：失败重试与超时。
-   Branch / Condition：条件分支。
-   Error Handler：异常处理。
-   Trace / Logs：追踪每个阶段。

### 2.6 优势

-   结构清晰、容易理解。
-   易调试、易测试。
-   成本与执行时间相对可预测。
-   Agent职责明确。
-   阶段产物易追踪、便于复用。
-   适合标准化和重复任务。

### 2.7 劣势与风险

-   灵活度较低。
-   固定流程可能包含不必要步骤。
-   前序错误可能被后续阶段放大。
-   阶段交接可能损失上下文和原始信息。
-   如果没有反馈回路，失败后难以纠正。

**信息交接建议：**保留原始资料、结构化数据、结论、引用、文件、上游任务ID，不要只传递一段压缩摘要。

### 2.8 适用场景

-   文件处理：读取 → 清洗 → 分析 → 输出。
-   内容生成：研究 → 写作 → 校对。
-   代码生成：生成 → 格式化 → 构建 → 测试。
-   文档审核、固定业务流程、审批、数据转换。
-   任务步骤和依赖较稳定的工作。

## 3. Orchestrator（编排式 / 中心调度）

### 3.1 核心概念

Orchestrator（编排器）是一个负责整体目标、任务拆分、Agent选择、调度、评估和动态调整的中心角色。

**核心原则：中心编排器根据当前状态和执行结果，动态决定下一步。**

它可以是LLM
Agent，也可以是结合模型判断与程序规则的组件；并不要求所有调度逻辑都由模型完成。

### 3.2 结构

``` mermaid
flowchart TD
    U[用户任务] --> O[Orchestrator]
    O --> R[Research Agent]
    O --> C[Coding Agent]
    O --> T[Testing Agent]
    O --> D[Documentation Agent]
    R --> O
    C --> O
    T --> O
    D --> O
    O --> F[最终输出]
```

### 3.3 Orchestrator的职责

-   理解目标和约束。
-   分解任务、建立依赖。
-   选择合适的Agent或工具。
-   分配任务并提供上下文。
-   读取执行结果。
-   判断质量与是否完成。
-   决定继续、重试、返工、并行或换Agent。
-   维护全局状态和预算。

### 3.4 决策循环

``` mermaid
flowchart TD
    A[读取当前状态] --> B[分析目标与缺口]
    B --> C[选择下一任务/Agent]
    C --> D[调用Agent或工具]
    D --> E[收集结果]
    E --> F{是否完成？}
    F -->|否| A
    F -->|是| G[最终输出]
```

可概括为 **Observe → Plan → Act → Evaluate →
Replan**（观察、规划、行动、评估、重新规划）。

### 3.5 例子：开发学生信息系统

目标：Go + Gin + SQLite，学生CRUD、筛选、分页、REST API、Docker。

可能的动态执行过程：

1.  分析需求与任务边界。
2.  调用Database Agent设计数据模型。
3.  数据模型确认后调用Coding Agent。
4.  实现部分接口后调用Testing Agent。
5.  测试失败，分析是代码还是数据约束问题。
6.  调用Coding Agent修复。
7.  再测试；通过后进入部署。
8.  部署失败时调用DevOps Agent诊断。

执行路径会根据实际结果改变，不是所有步骤一开始就完全确定。

### 3.6 工程组件

  组件               职责
  ------------------ -----------------------------------
  Orchestrator       动态规划与调度
  Task Planner       拆分任务与依赖
  Agent Registry     登记Agent能力、工具、限制
  Execution Engine   执行、并行、超时与重试
  State / Memory     保存任务和全局上下文
  Evaluator          评估执行质量
  Guard / Budget     控制轮次、权限、Token、时间和成本

### 3.7 优势

-   动态适应任务。
-   可根据结果调整计划。
-   支持并行执行。
-   可以处理返工、异常和重试。
-   适合跨专业、多步骤、目标复杂的工作。

### 3.8 劣势与风险

-   编排器可能错误拆解或选择Agent。
-   中心决策可能形成瓶颈。
-   多轮规划和调用会提高Token、时间及工具成本。
-   调度逻辑复杂，测试和排障难度高。
-   可能陷入重复调用或无效循环。

**治理建议：**设置最大迭代次数、任务数量、Token/费用预算、超时、重试次数、权限边界、人工审批和明确完成条件。

### 3.9 适用场景

-   复杂软件开发。
-   深度研究和分析。
-   动态浏览器自动化。
-   跨工具业务流程。
-   需要根据中间结果决定后续路线的任务。

## 4. Blackboard（白板式 / 共享状态协作）

### 4.1 核心概念

多个Agent共享一个工作空间（Blackboard）。Agent读取当前信息，判断自己是否能够推进某项工作，必要时认领、执行并更新共享状态。其他Agent再根据新状态继续行动。

**核心原则：通过共享状态实现间接协调，Agent不一定直接互相通信，也不一定有中心智能调度者。**

Blackboard不是必须使用视觉白板。它可以是数据库、共享文档、文件系统、Git仓库、事件流或组合的共享工作空间。

### 4.2 结构

``` mermaid
flowchart TD
    B[共享白板 / Blackboard]
    B <--> R[Research Agent]
    B <--> A[Analysis Agent]
    B <--> C[Coding Agent]
    B <--> T[Testing Agent]
    B <--> D[Documentation Agent]
```

### 4.3 白板应该存储什么？

推荐把白板设计成结构化共享状态，而不是无限增长的聊天记录。

  区域        内容         示例
  ----------- ------------ ---------------------------------------
  Goal        目标与约束   开发学生系统，使用Go/SQLite
  Facts       已验证事实   数据库字段、接口约束
  Tasks       任务及状态   Open、In Progress、Blocked、Completed
  Artifacts   产物索引     代码、SQL、报告、测试结果
  Questions   未解决问题   分页逻辑、权限边界
  Decisions   决策及依据   REST API、数据库选型

可为每条记录保存ID、创建者、时间、版本、来源、状态和相关任务ID。

### 4.4 Agent自主协作流程

``` mermaid
flowchart TD
    A[白板状态变化] --> B[Agent读取状态]
    B --> C{是否有可贡献的工作？}
    C -->|否| D[等待/退出/稍后再检查]
    C -->|是| E[认领任务]
    E --> F[自主执行]
    F --> G[发布产物或结论]
    G --> H[更新白板状态]
    H --> A
```

Agent可通过轮询或事件通知获知更新。并非每个Agent都需要持续运行，也可以被唤醒后检查共享状态。

### 4.5 例子：自主开发学生信息系统

初始白板只有目标与需求。

1.  Planner
    Agent发现任务尚未拆分，创建数据库、API、开发、测试和部署任务。
2.  Database Agent发现数据库任务开放且依赖满足，认领并设计SQLite结构。
3.  Coding
    Agent读取已发布的数据库和API规范，认领开发任务并提交代码产物。
4.  Testing Agent发现新代码，执行测试并发布失败记录。
5.  Coding Agent看到失败记录，认领修复任务。
6.  Testing Agent再次验证。
7.  DevOps Agent看到测试通过且部署任务开放，执行Docker构建和部署。
8.  白板状态和完成条件满足后，系统停止或等待下一任务。

Agent之间可以不直接发送消息，而是通过任务、产物、问题和状态变化间接协调。

### 4.6 工程实现

  技术/组件                     作用
  ----------------------------- -----------------------------
  SQLite / PostgreSQL           共享任务、事实、决策和状态
  Redis                         缓存、锁、租约、协调
  RabbitMQ / Kafka              事件与异步通知
  Git                           代码共享、版本和变更记录
  Filesystem / Object Storage   文件与产物存储
  WebSocket / SSE               实时状态展示
  Agent Runtime                 各Agent推理、工具调用和执行

这些组件并非必须全部使用。小型Demo可以用SQLite + 文件系统 + 轮询开始。

### 4.7 优势

-   Agent之间高度解耦。
-   可以异步、并行协作。
-   新Agent相对容易加入。
-   适合动态发现任务和持续推进。
-   共享产物和事实，减少直接通信依赖。
-   适合开放式、长期或探索性任务。

### 4.8 劣势与风险

-   多Agent可能重复认领或执行任务。
-   同时修改文件可能产生冲突。
-   Agent可能反复行动而无法收敛。
-   白板信息会膨胀或过时。
-   任务无人认领时可能停滞。
-   成本、运行时间和行为更难预测。
-   需要解决状态一致性、权限、并发与完成条件。

### 4.9 可靠性机制

成熟白板系统通常需要：

-   **Task Claim**：原子任务认领，防止重复执行。
-   **Lease / Timeout**：任务租约与超时，Agent失效后可回收。
-   **Versioning**：版本控制与乐观并发更新。
-   **Conflict Resolution**：文件、状态与决策冲突处理。
-   **Provenance**：来源与可信度追踪，区分事实和假设。
-   **TTL / Cleanup**：清理过期信息。
-   **Budget**：Token、工具、时间和费用预算。
-   **Completion Criteria**：明确完成条件与终止规则。

## 5. 三种模式的控制权差异

``` mermaid
flowchart TD
    P[Pipeline：流程定义控制执行路径]
    O[Orchestrator：中心Agent动态决策]
    B[Blackboard：共享状态驱动分布式协作]
```

  -----------------------------------------------------------------------------------------
  关键问题             Pipeline          Orchestrator           Blackboard
  -------------------- ----------------- ---------------------- ---------------------------
  谁决定下一步？       预设流程          中心编排器             Agent根据共享状态和规则

  谁分配工作？         流程/静态规则     Orchestrator           自主认领或状态触发

  如何知道前序结果？   接收阶段输入      Orchestrator传递结果   读取共享状态/产物

  失败如何处理？       预设分支或回路    编排器动态决定         发布问题，Agent再行动

  如何并行？           预定义分支        编排器安排             多Agent可同时处理独立任务

  终止由谁判断？       流程结束条件      Orchestrator           全局规则/状态/监控机制
  -----------------------------------------------------------------------------------------

## 6. 同一任务的三种做法

任务：分析企业技术架构、设计数据库、开发后端、测试和部署。

### Pipeline

``` text
Research → Architecture → Database → Coding → Testing → Deployment
```

路线提前设计；每个阶段交付后进入下一个步骤。需要通过预设回路处理失败。

### Orchestrator

``` text
Orchestrator
  ├─ 调用Research
  ├─ 评估结果
  ├─ 调用Architecture
  ├─ 调用Database
  ├─ 调用Coding
  ├─ 调用Testing
  ├─ 测试失败 → 调用Coding修复
  └─ 测试通过 → 调用Deployment
```

中心Agent根据结果动态调整路线。

### Blackboard

``` text
Shared Workspace
  ├─ Requirements
  ├─ Architecture
  ├─ Database
  ├─ Code
  ├─ Tests
  ├─ Open Questions
  └─ Deployment

Research / Database / Coding / Testing / DevOps
各自读取共享状态，判断是否有可执行任务，
认领、执行并更新共享状态。
```

## 7. Scheduler与Orchestrator：不要混淆

白板式并不意味着系统完全没有协调组件。可以没有中心智能调度Agent，但仍然有普通Scheduler/Controller。

  -----------------------------------------------------------------------------------------------------
                          Orchestrator                              Scheduler / Controller
  ----------------------- ----------------------------------------- -----------------------------------
  性质                    智能决策型                                程序规则型

  决策                    分析目标、选择Agent、调整计划             检查状态、依赖、锁、超时

  是否需要LLM             通常需要或使用智能决策                    不需要

  例子                    "测试失败可能是数据库设计，先让Database   "依赖完成且任务为Ready，允许认领"
                          Agent检查"                                
  -----------------------------------------------------------------------------------------------------

例如，Scheduler通过规则判断任务是否可以执行：

``` js
function isTaskReady(task, tasks) {
  return task.dependencies.every((id) => {
    const dependency = tasks.find((item) => item.id === id);
    return dependency?.status === "completed";
  });
}
```

规则负责可靠性，Agent负责理解和判断，两者可以结合。

## 8. 混合架构：现实系统通常不是三选一

``` mermaid
flowchart TD
    U[用户需求] --> O[Orchestrator]
    O --> P[任务规划]
    P --> B[共享工作空间]
    B --> R[Research Agent]
    B --> C[Coding Agent]
    B --> T[Testing Agent]
    B --> S[Security Agent]
    R --> B
    C --> B
    T --> B
    S --> B
    B --> G[规则检查 / 质量门禁]
    G --> O
    O --> D{是否完成？}
    D -->|否| P
    D -->|是| F[交付]
```

  模块                     可采用的模式
  ------------------------ ---------------------------
  需求理解与拆分           Orchestrator
  资料收集                 Pipeline / Agent
  多领域开放研究           Blackboard
  代码开发                 Orchestrator + Blackboard
  格式化、构建、单元测试   Pipeline
  测试失败修复             Orchestrator Loop
  多Agent审查              Blackboard
  Docker构建与部署         Pipeline
  全局进度、预算与权限     Orchestrator / 程序规则

混合架构的价值：把稳定的工作交给流程，把动态决策交给编排器，把需要多方持续贡献的信息与任务放在共享空间。

## 9. 架构选择指南

  任务特征                   推荐模式                    原因
  -------------------------- --------------------------- ------------------------
  固定、重复、步骤明确       Pipeline                    可控、稳定、成本可预测
  复杂且路径不确定           Orchestrator                动态拆分、调度、返工
  开放式探索，多方持续贡献   Blackboard                  状态共享、自主协作
  代码生成与验证             Pipeline + Loop             流程稳定且允许修复
  完整应用开发               Orchestrator + Blackboard   动态规划与共享产物
  复杂故障排查               Blackboard / Orchestrator   多线索、多角色、迭代
  长期研究                   Blackboard                  知识累积、动态发现任务
  文档处理                   Pipeline                    步骤稳定

## 10. 自己实现：循序渐进的三个Demo

### Demo 1：Pipeline（低难度）

目标：4个Agent完成一份技术报告。

``` text
Research → Analyst → Writer → Reviewer
```

实现要求： - Agent各自单一职责。 - 输出统一JSON结构。 -
下游读取上游结果。 - 记录时间、Token、调用结果和错误。

学习重点：任务交接、提示词、输入输出契约、上下文传递。

### Demo 2：Orchestrator（中等难度）

目标：由中心Agent动态调度多个Worker。

``` text
Orchestrator → 选择Agent → 执行 → 评估 → 再规划
```

实现要求： - 不提前固定所有步骤。 - Orchestrator决定调用哪个Agent。 -
支持并行。 - 支持失败重试。 - 设置最大执行轮数和预算。

学习重点：Tool Calling、任务规划、动态调度、反馈循环。

### Demo 3：Blackboard（中高难度）

目标：多个Agent围绕共享状态自主协作。

``` text
Shared Blackboard
  Tasks / Facts / Questions / Artifacts / Decisions

Research / Coding / Testing / Review
读取 → 判断 → 认领 → 执行 → 更新
```

实现要求： - SQLite存储任务和共享状态。 - 文件系统保存产物。 -
Polling或事件触发。 - 原子任务认领、租约与超时。 - 并行Agent。 -
冲突处理。 - 自动结束条件。

学习重点：Shared State、Agent
Memory、Event-Driven、Concurrency、自治协作。

## 11. 建议的学习顺序

1.  **Pipeline**：先掌握Agent职责、输入输出、执行状态与错误处理。
2.  **Orchestrator**：学习动态规划、工具调用、调度、并行和返工。
3.  **Blackboard**：学习共享状态、任务认领、并发、事件和系统收敛。
4.  **Hybrid**：把三种模式组合到一个真实项目中，按任务性质选择机制。

不建议一开始就堆很多Agent。先让一个小系统可靠完成任务，再增加协作复杂度。

## 12. 最终总结

### Pipeline：按流程协作

智能被组织在预定义的步骤中。重点是稳定、可控、可重复地完成任务。

### Orchestrator：按决策协作

智能集中于任务规划与调度。重点是动态决定下一步做什么、调用谁、如何处理结果。

### Blackboard：按共享状态协作

智能分布在多个Agent中，围绕共同的信息与任务空间自主贡献。重点是解耦、异步、持续推进。

三者不是严格的先进程度排序，也不必互相替代。**Pipeline强调确定性，Orchestrator强调决策能力，Blackboard强调协作与自主性。**成熟系统往往混合使用三种模式。

真正的多Agent工程难题不在于Agent数量，而在于：如何让多个智能体在共享环境中可靠地行动、避免重复和冲突、保持信息质量、控制成本，并让任务最终收敛。
