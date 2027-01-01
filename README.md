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

## 开源贡献

### 已合并 PR

| 项目 | PR | 内容 |
| --- | --- | --- |
| [agents-flex/agents-flex](https://github.com/agents-flex/agents-flex) | [#131](https://github.com/agents-flex/agents-flex/pull/131) | 修复 `DefaultRerankModel.rerank` 修改不可变入参列表及部分重排结果空指针问题 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4491](https://github.com/chinabugotech/hutool/pull/4491) | 修复 `NumberUtil.divisor` / `multiple` 对负数和 0 的处理 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4497](https://github.com/chinabugotech/hutool/pull/4497) | 修复 `DesensitizedUtil.passport` / `creditCode` 遇到短输入时未脱敏 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4502](https://github.com/chinabugotech/hutool/pull/4502) | 修复 `Morse.encode` 处理增补平面字符时错位并丢失后续字符的问题 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4504](https://github.com/chinabugotech/hutool/pull/4504) | 修复 `Version` 数字段超过 int 范围后比较错误的问题 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4506](https://github.com/chinabugotech/hutool/pull/4506) | 修复 `RadixUtil.decode` 超过 `Long.MAX_VALUE` 时静默溢出的问题 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4509](https://github.com/chinabugotech/hutool/pull/4509) | 修复 `PageUtil` 在大页码下 `start`/`end` 整数溢出为负数的问题 |

### 待审核 PR

以下 PR 已提交到上游仓库，目前等待维护者审核中。

| 项目 | PR | 内容 |
| --- | --- | --- |
| [agentscope-ai/agentscope-java](https://github.com/agentscope-ai/agentscope-java) | [#5198](https://github.com/agentscope-ai/agentscope-java/pull/5198) | 完善链路追踪的 GenAI provider、可选消息事件和 tracer 注入 |
| [agentscope-ai/agentscope-java](https://github.com/agentscope-ai/agentscope-java) | [#5214](https://github.com/agentscope-ai/agentscope-java/pull/5214) | 修复 harness 文件系统读取抛异常时的回退处理 |
| [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) | [#5125](https://github.com/agentscope-ai/agentscope/pull/5125) | 修复 OpenAI Formatter 拼接续接的工具结果文本块时误插入换行 |
| [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) | [#5243](https://github.com/agentscope-ai/agentscope/pull/5243) | 修复结构化输出后的下一次普通回复仍携带上一轮结构化输出提示的问题 |
| [spring-projects/spring-ai](https://github.com/spring-projects/spring-ai) | [#7704](https://github.com/spring-projects/spring-ai/pull/7704) | 修复 Prompt Engineering Patterns 文档中损坏的图片引用 |
| [langchain4j/langchain4j-community](https://github.com/langchain4j/langchain4j-community) | [#1006](https://github.com/langchain4j/langchain4j-community/pull/1006) | 为百度千帆补齐流式场景下的部分 tool calls 支持 |
| [langchain4j/langchain4j-community](https://github.com/langchain4j/langchain4j-community) | [#1008](https://github.com/langchain4j/langchain4j-community/pull/1008) | 为 Xinference 新增语音转文字和文字转语音模型支持 |
| [dromara/Sa-Token](https://github.com/dromara/Sa-Token) | [#1024](https://github.com/dromara/Sa-Token/pull/1024) | 修复 `searchList` 反序时修改入参列表的问题，兼容不可变列表 |
| [dromara/Sa-Token](https://github.com/dromara/Sa-Token) | [#1025](https://github.com/dromara/Sa-Token/pull/1025) | 修复 `joinParam` 未把查询参数拼在 `#fragment` 之前的问题 |
| [dromara/Sa-Token](https://github.com/dromara/Sa-Token) | [#1026](https://github.com/dromara/Sa-Token/pull/1026) | 修复 `spliceTwoUrl` 拼接路径时斜杠数量不规范的问题 |
| [dromara/Sa-Token](https://github.com/dromara/Sa-Token) | [#1027](https://github.com/dromara/Sa-Token/pull/1027) | 修复 `getRandomNumber` 在大区间时的 int 溢出 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4530](https://github.com/chinabugotech/hutool/pull/4530) | 修复 `MetaUtil` 表名含 `_` 或 `%` 时误匹配其他表的问题 |
| [chinabugotech/hutool](https://github.com/chinabugotech/hutool) | [#4536](https://github.com/chinabugotech/hutool/pull/4536) | 修复 `IndexedComparator` 两个元素都不在索引中时 `compare` 恒返回 1、违反 Comparator 契约的问题 |
| [alibaba/spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba) | [#5461](https://github.com/alibaba/spring-ai-alibaba/pull/5461) | Store 文本搜索与默认 locale 解耦（土耳其语 locale 下漏匹配） |

## 正在关注

- AI Agent 应用开发：工具调用、检索增强和多轮对话
- Java 后端工程：权限、数据访问和常见中间件
