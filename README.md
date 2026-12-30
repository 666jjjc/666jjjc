# 你好，我是jj 👋

宁夏大学软件工程本科在读（2023.09 - 2027.06），方向是 **Java 后端 + AI Agent 应用开发**。

## 关于我

- 软件工程专业本科在读，正在准备 Java 后端 / AI Agent 应用开发方向的实习
- 主要用 Java 和 Spring Boot 做后端，关注高并发下的一致性、工具调用、检索和多轮对话
- 正在参与 Agent 与 Java 开源项目，向 AgentScope、Spring AI、LangChain4j 等仓库提交 PR

## 技术栈

- **语言**：Java 21
- **后端**：Spring Boot、MyBatis-Plus、Spring Data JPA、Maven
- **AI / Agent**：Spring AI、工具调用（Tool Calling）、BM25 检索、OpenAI 兼容接口
- **数据与中间件**：MySQL、Redis、RabbitMQ、MinIO
- **工程与前端**：Docker、Git、Vue 3、Element Plus

## 代表项目

| 项目 | 简介 | 技术栈 |
| --- | --- | --- |
| [flash-voucher-system](https://github.com/666jjjc/flash-voucher-system) | 高并发限时消费券发放与核销系统。Redis Lua 原子预扣库存与每人限领，RabbitMQ 异步发券，死信落库补偿，Redis/MySQL 库存对账。本地验证 120 用户抢 100 张券，0 超发、0 重复领取。 | Java 21、Spring Boot、Redis、RabbitMQ、MySQL、MyBatis-Plus |
| [device-fault-agent](https://github.com/666jjjc/device-fault-agent) | 设备故障排查 Agent。显式工具调用循环查询设备台账、维修历史并检索手册，回答标注出处；报修只生成待确认提案，人工确认后才写工单。工具轨迹落库，模型失败时回退到手册原文，带离线评测集。 | Java 21、Spring Boot、BM25、MySQL、OpenAI 兼容接口 |
| [device-management-system](https://github.com/666jjjc/device-management-system) | 设备管理系统。按学院、专业、班级管理设备台账和维修工单，包含按钮级权限、按角色划分的数据权限和操作审计，是故障排查 Agent 对接的业务系统。 | Java 21、Spring Boot、Spring AI、MyBatis-Plus、MySQL、Redis、MinIO、Vue 3 |
| [doc-kb-agent](https://github.com/666jjjc/doc-kb-agent) | 文档知识库 Agent。上传 PDF、Word、Markdown 或纯文本后提问，检索原文并调用工具，回答附带文档名、位置和原文摘录，支持多轮会话与工具轨迹记录。 | Java 21、Spring Boot、BM25、MySQL、Redis |

## 开源参与

向 Agent 与 Java 生态项目提交过 PR，涉及工具调用、Agent 循环、文档检索等方向。具体记录见 [我的 Pull Requests](https://github.com/pulls?q=is%3Apr+author%3A666jjjc)。

## 我在关注

- Agent 工具调用的可靠性：参数校验、失败重试、轨迹记录
- 检索质量：BM25、向量检索与引用溯源
- Java 后端工程化：权限、数据一致性、可观测性

## 联系我

- GitHub：[@666jjjc](https://github.com/666jjjc)
- 邮箱：2061798997@qq.com
