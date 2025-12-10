# Project Context

## Purpose
MoneyMakingFramework是一个基于Spring Cloud Alibaba技术栈的微服务基础框架，旨在搭建一个稳定、高效、易扩展的微服务架构平台。项目集成阿里云原生组件，为业务系统提供统一的基础设施支持，降低微服务开发和维护成本。

**核心目标**：
- 构建企业级微服务基础框架
- 深度整合阿里云生态组件
- 提供标准化的开发规范和最佳实践
- 实现高可用、高性能的技术架构

## Tech Stack

### 核心技术栈
- **Java**：JDK 21 (LTS)
- **Spring Boot**：3.3.5
- **Spring Cloud**：2023.0.3
- **Spring Cloud Alibaba**：2023.0.1.2
- **Maven**：项目管理

### 阿里云组件集成
- **Nacos**：服务注册与配置中心
- **Sentinel**：服务限流与降级
- **RocketMQ**：消息中间件
- **Seata**：分布式事务
- **Dubbo**：RPC服务框架
- **ARMS**：应用监控
- **SchedulerX**：分布式任务调度
- **SMS**：短信服务
- **OSS**：对象存储
- **SLS**：日志服务

### 数据库技术
- **MySQL**：关系型数据库主存储
- **Redis**：缓存与分布式锁
- **MyBatis Plus**：ORM框架
- **ShardingSphere**：分库分表中间件

### 其他组件
- **Spring Security + OAuth2**：认证授权
- **Spring Cloud Gateway**：API网关
- **XXL-Job**：分布式任务调度（可选）
- **EasyExcel**：Excel处理
- **Lombok**：减少样板代码
- **MapStruct**：对象转换
- **Swagger**：API文档生成

### 开发工具
- **Docker + K8s**：容器化部署
- **Jenkins**：CI/CD流水线
- **SonarQube**：代码质量检查
- **Prometheus + Grafana**：监控告警

## Project Conventions

### 代码风格
- **命名规范**：
  - 类名：大驼峰式（例：UserService）
  - 方法名：小驼峰式（例：getUserById）
  - 常量：全大写下划线（例：MAX_RETRY_TIMES）
  - 包名：全小写，分层清晰（例：com.mmf.user.service） 

- **代码格式**：
  - 使用4个空格缩进，不使用Tab
  - 每行代码不超过120字符
  - 类成员按顺序排列：静态变量 > 实例变量 > 构造方法 > 公开方法 > 私有方法
  - 删除所有无用导入和冗余代码
  - 使用 **Lombok** 注解简化代码（`@Slf4j`, `@Data`, `@Builder`等） 
  - 统一使用 **UTF-8** 编码

- **注释规范**：
  - 所有公开方法和类必须添加JavaDoc注释
  - 复杂业务逻辑需添加注释说明
  - TODO标记需注明作者和日期
  - 注释使用中文描述（适当使用英文）

### 架构模式
- **分层架构**：Controller → Service → Manager → Mapper
- **领域驱动设计（DDD）**：核心业务模块采用DDD模式
- **微服务拆分原则**：
  - 单一职责原则，按业务领域拆分
  - 服务间通过RPC或RESTful API通信
  - 使用版本号管理服务接口
  - 异步场景使用消息队列解耦

- **设计模式应用**：
  - 工厂模式：对象创建
  - 策略模式：业务流程差异化
  - 模板方法：通用流程抽象
  - 观察者模式：事件驱动

### 测试策略
- **单元测试**：
  - 所有Service层方法需编写单元测试
  - 覆盖率要求：行覆盖率≥80%，分支覆盖率≥70%
  - 使用JUnit 5 + Mockito框架

- **集成测试**：
  - 核心业务流的端到端测试
  - 数据库集成测试使用H2内存数据库
  - 模拟外部服务调用

- **契约测试**：
  - 使用Spring Cloud Contract验证服务间契约

- **性能测试**：
  - 关键接口进行JMeter压测
  - 并发场景测试，验证系统稳定性

### Git Workflow
- **分支管理策略**：
  - `main`：主分支，保证随时可部署
  - `develop/*`：开发分支，集成新特性
  - `feature/{developer}/*`：功能分支，开发新功能
  - `hotfix/*`：热修复分支，紧急Bug修复
  - `gray/*`：灰度分支，测试新功能
  - `release/*`：发布分支，版本发布准备

- **Commit规范**：
  - 使用Angular Commit规范
  - `feature`：新功能
  - `hotfix`：Bug修复
  - `merge`：合并分支
  - `docs`：文档更新
  - `style`：代码格式调整
  - `refactor`：代码重构
  - `test`：测试相关
  - `chore`：构建工具或辅助工具

- **Code Review**：
  - 所有代码必须经过至少1人Review
  - Reviewer需检查代码质量、业务逻辑和性能
  - 自动化检查通过后方可合并

## Domain Context

### 业务领域
MoneyMakingFramework是一个通用的微服务业务框架，可支持多种业务场景：
- 电商交易领域
- 金融支付领域
- 供应链管理
- 用户中台服务
- 数据中台服务

### 核心概念
- **租户隔离**：支持多租户架构，数据隔离
- **分布式事务**：使用Seata实现TCC或Saga模式
- **服务治理**：服务注册、发现、熔断、降级、限流
- **链路追踪**：集成SkyWalking或Zipkin
- **配置中心**：使用Nacos实现动态配置管理

### 安全要求
- **认证授权**：基于JWT + OAuth2的统一认证
- **数据加密**：敏感数据加密存储和传输
- **接口安全**：防重放、防篡改、限流控制
- **日志审计**：关键操作记录审计日志

## Important Constraints

### 技术约束
- JDK版本必须21及以上
- 所有外部依赖需评估安全漏洞
- 不得使用已停止维护的开源组件
- 服务依赖保持松耦合，禁止循环依赖

### 性能约束
- API接口响应时间≤500ms（95分位）
- 系统可用性≥99.9%
- 支持水平扩展，无状态服务设计
- 数据库单表数据量超过1000万需分表

### 运维约束
- 所有服务必须支持Docker容器化
- 提供健康检查接口（/actuator/health）
- 日志统一格式，接入SLS日志服务
- 异常信息不得暴露给客户端

### 合规约束
- 遵守数据保护法规（GDPR、PIPL）
- 金融相关功能需符合监管要求
- 用户数据加密存储，敏感信息脱敏
- 定期进行安全审计和漏洞扫描

## External Dependencies

### 阿里云账号依赖
-阿里云RAM账号，具备以下服务权限：
  - Nacos服务权限
  - RocketMQ访问权限
  - OSS对象存储权限
  - SMS短信服务权限
  - ARMS监控权限

### 内部系统依赖
-统一身份认证中心（IAM）
-审计日志系统
-消息推送服务
-文件存储服务
-支付网关服务

### 第三方服务
-短信服务商（阿里云SMS）
-支付渠道（支付宝、微信）
-第三方登录服务（微信）
-地图服务（高德地图）
-文件上传（OSS）
-推送服务（极光推送、个推）

### 监控依赖
-Prometheus监控平台
-Grafana可视化面板
-ELK日志分析平台
-SkyWalking链路追踪
