# Domain-Driven Design Course（领域驱动设计课程）

ThoughtWorks 中国区咨询团队出品的 DDD 实战化培训课程资料集合，涵盖从战略设计到战术落地的完整知识体系。

## 课程来源

- **DDDChina 2019 Conference** — 实战化领域驱动设计工作坊（概念讲解 + 操作手册 + 产出物图例）
- **ES101 / DDD201 训练营**（2020） — 两阶段系统培训
  - 第一阶段 ES101：事件风暴概述、事件风暴实操
  - 第二阶段 DDD201：子域与限界上下文、领域模型设计、领域模型落地、分层架构、微服务
- **DDD 工作坊基准化操作手册 v2.5** — ThoughtWorks 内部标准化版本
- **《实现领域驱动设计》**（Vaughn Vernon） — 参考书目（14章，542页）
- **Product Team — Ways of Working** — 产品团队协作模式参考

## 核心知识体系

### 战略设计（Strategic Design）

| 概念 | 说明 |
|------|------|
| **事件风暴 (Event Storming)** | Alberto Brandolini 提出的协作建模方法，ThoughtWorks 2015 年引入中国实践。流程：识别领域事件 → 识别决策命令 → 识别领域名词 → 识别限界上下文 → 梳理上下文依赖关系 → 识别弹性边界 → 划分问题子域 |
| **限界上下文 (Bounded Context)** | 明确的业务边界，同一名词在不同上下文中可能有不同含义（如 BlankQuiz 在题目上下文是生命周期管理，在试卷上下文是分数关联） |
| **子域 (Subdomain)** | 问题空间的划分——核心域、支撑域、通用域。限界上下文是解决方案空间的对应 |
| **上下文映射 (Context Mapping)** | 限界上下文之间的依赖关系和集成模式 |
| **统一语言 (Ubiquitous Language)** | DDD 三原则之一：在明确的限界上下文中使用统一语言 |

### 战术设计（Tactical Design）

| 概念 | 说明 |
|------|------|
| **聚合 (Aggregate)** | 一组具有相关性和生命周期的领域对象集合，与事件风暴产出一一对应 |
| **聚合根 (Aggregate Root)** | 聚合的入口实体，一般与聚合同名 |
| **实体 (Entity)** | 有唯一 ID 和状态的领域对象 |
| **值对象 (Value Object)** | 没有 ID、不可变的领域对象（如 Address） |
| **领域服务 (Domain Service)** | 不属于任何实体的业务逻辑 |
| **领域事件 (Domain Event)** | 由聚合根产生，定义在 Domain 层 |
| **工厂 (Factory)** | 用来创建实体和值对象（Method 或 Class） |
| **资源库 (Repository)** | 聚合的持久化接口，定义在 Domain 层，实现在 Infrastructure 层 |

### 分层架构（Onion Architecture / 洋葱架构）

四层结构，依赖方向从外向内，各层用独立 Jar/Module 强隔离：

1. **Representation 层** — 对外接口（Request/Response 对象），数据格式校验，转换为 Application 层 DTO
2. **Application 层** — DTO/Command/Exception 定义，ApplicationService（接收 Command，调用 Domain 层，事务处理，发送 DomainEvent）。服务方法与业务用例一一对应，本身不含业务逻辑
3. **Domain 层** — Aggregation/Entity/ValueObject 定义，Repository/Client 接口（依赖反转），DomainEvent 定义
4. **Infrastructure 层** — RepositoryImpl、ClientImpl、消息发送、Convert（DB/三方数据 → Domain 对象），数据库实体用 PO 后缀

### 微服务

- 从大泥球到分布式泥坑的警示
- DDD 限界上下文作为微服务拆分的天然边界
- 领域对象封闭性、业务术语使用、资源库 save 等实践要点

## DDD 三原则

1. **统一语言** — Speak a ubiquitous language within an explicitly bounded context
2. **协作探索模型** — Domain practitioners and software practitioners creatively collaborate to explore models
3. **聚焦核心域** — Focus on the core domain

## 工作坊流程（基准化版本）

### 战略设计产出物
- 事件风暴结果图
- 限界上下文依赖关系图
- 弹性边界划分图
- 子域划分图

### 战术设计产出物
- 领域模型设计图
- 重构产出物
- 业务服务划分
- 业务服务接口能力识别

## Knowledge Available

- `_cache/` — 14 份文档已索引（PDF/PPTX → Markdown）
- `_topics/` — （空，AI 在分析过程中写入）
- `_requirements/` — （已初始化）
