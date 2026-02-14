<!-- source: DDD_session.pptx -->

<!-- Slide number: 1 -->
小游戏(一)
 请分类

### Notes:
 DDD 一上来就讲战略战术让人很懵,所以换一种方式,探讨它的本质

 步骤:
 邀请一个人进行分类
 邀请两个人一起进行分类

 思考:
 分类标准是什么?
 如果多人一起分类,分类标准怎么达成共识?

 引出:

<!-- Slide number: 2 -->
小游戏(二)
 请分类

### Notes:
 步骤:
 邀请更多人一起进行分类

 思考:
 如何定义分类标准? 怎么达成共识?

 回想刚才多人参与两个小游戏时候的操作过程,总结其中的过程

 1, 我们的问题是什么?
 对图形进行分类

 2, 在分类的过程中,我们需要定义问题,,需要达到什么标准才算解开这个问题?
 协作,描述问题域及其子域,统一标准,标准不存在二义性

 3, 也就是说在战略上明确了问题域,以及解决这个问题域的子域,那么这个问题就解开了

 4, 怎么找到子域? 事件风暴

<!-- Slide number: 3 -->
事件风暴
 识别领域事件

 识别决策命令

 识别领域名词

 识别界限上下

 识别弹性边界

 梳理界限上下文依赖关系

### Notes:
 梳理业务找到依赖关系

 怎么梳理业务?
  从**已**,什么人做了什么事,两个维度按照时间线来梳理业务

  一遍一遍的补充和完善,统一语言,统一概念,原子性,不可拆分

 找到依赖关系

<!-- Slide number: 4 -->
建模
 聚合

 聚合根

 实体

 值对象

 服务(领域服务、应用服务)

 业务服务接口

### Notes:
选择并聚焦一个限界上下文，将领域名词与其所相关的所有决策命令和领域事件放在一起。
基于聚合、聚合根、实体、值对象的定义和识别原则，将所有领域名词按照其所具备的业务概念联系起来，并识别为适合的类型。
用实线联系聚合内的实体，用虚线联系对另一个聚合的引用。
识别实体与实体、实体与值对象之间的数量对应关系，并按照图例所示的要求进行标识。
在分析的过程中不断的检验、发现和补充缺失的重要业务概念，消除二义性，统一语言，迭代式的完善模型。
将聚合相关的决策命令和领域事件放置到该聚合的聚合根上方。
在建模完成后，可以利用未来可能性较高的相关业务变更需求来检验模型的合理性（业务响应力），看看是否只需要做少量修改即可匹配新的业务需求。

<!-- Slide number: 5 -->
洋葱架构
战术层面架构讨论基础基于Onion Architecture，定义四层代码结构：Representation层、Application层、Domain层、Infrastructure层。各层使用独立Jar包或Module强隔离，各层依赖顺序按图所示从外向内。  2.Representation层对象包括：* 包括通过各种协议对外暴露的接口，该层内包含Request/Response对象定义（强制定义此对象，避免直接对外暴露领域对象）。但暂不对Request/Response外的其它DTO对象定义形式有要求，推荐可使用inner class或定义DTO class。* 基于异常数据尽早拒绝服务的原则，该层包含数据格式校验逻辑，* 该层包含convert对象定义，负责将Request/Response对象转换为Application层定义的DTO对象，装入Application层定义的Command中，以Application层定义的ApplicationService为入口操作。* Representation层只包括Request/Response对象定义，统一使用Request/Response后缀。其可携带Application层定义的DTO对象。3.Test层定义：* Test中可包含测试金子塔的4类测试，即单元测试、持久层测试、接口层测试、契约测试。* 如下建议可参考：单元测试是基础；持久层测试运行耗时久且易于发现可省略；接口层测试运行耗时久可考虑在端到端自动化测试中。

![图示 描述已自动生成](图片8.jpg)

### Notes:

<!-- Slide number: 6 -->
洋葱架构
4.Application层对象包括：* 用于入参/出参的DTO类型定义；* 用于携带DTO数据的Command类型定义；* 用于异常返回的Exception类型定义；* ApplicationService类型定义，用于接收并处理Command；在ApplicationService中可使用Domain层定义的的Entity、DomainService、Repository上的方法；Transaction处理；发送DomainEvent；* Application层包括DTO对象定义，统一使用Request/Response后缀，入口方法使用DTO对象作为入参和出参。5.Domain层对象包括：* Aggregation、Entity、ValueObject类型定义；* 用于依赖反转的Repository、Client接口类型定义；* DomainEvent和其携带的DTO数据类型定义在共享包中，在Domain层完成DomainEvent产生；* Domain层Aggregation、Entity、ValueObject等对象不使用后缀；   * Domain层可定义Domain Exception；   * Domain Event定义在Domain层（而非之前说的共享包）；Domain Event由Application层显示的发出（Optional）6.Infrastructure层对象包括：* 对Domain层定义的Repository的实现类RepositoryImpl，其内部包括JpaRepository；* 对Domain层定义的Client的实现类ClientImpl，负责加载外部接口数据；* 消息发送实现类；* Convert类，用于将DB，第三方数据契约等数据对象转换为Domain层对象；* Infrastructure层中定义的数据库实体对象统一使用PO（Persist Object）后缀

![图示 描述已自动生成](图片8.jpg)

### Notes:

<!-- Slide number: 7 -->
洋葱架构

![](图片6.jpg)

### Notes: