# 智桥 C++ AI·多模型对话与会话管理服务平台

以C++服务端为核心的多模型交互服务代码，围绕HTTP请求处理、模型适配、多会话上下文、数据库连接复用及消息异步入库组织功能。

本仓库基于[CppAIService](https://github.com/youngyangyang04/CppAIService)进行代码研读、复现与后续工程完善，保留上游提交来源及GPL-3.0许可证。当前代码中的既有服务框架与AI模块来源于上游；本文对其结构、配置依赖和扩展边界重新整理，未将其描述为从零原创实现。

## 模块结构

| 模块 | 代码位置 | 职责 |
| --- | --- | --- |
| HTTP服务 | `HttpServer/src/http` | 请求解析、响应组织与服务接入 |
| 路由 | `HttpServer/src/router` | 按请求路径和方法定位处理逻辑 |
| 中间件 | `HttpServer/src/middleware` | 中间件调用链及跨域处理 |
| 会话 | `HttpServer/src/session` | 会话对象与存储组织 |
| 数据库 | `HttpServer/src/utils/db` | MySQL连接封装与连接池 |
| 业务接口 | `AIApps/ChatServer/src/handlers` | 注册登录、会话、聊天、历史及上传相关入口 |
| 模型适配 | `AIApps/ChatServer/src/AIUtil/AIStrategy.cpp` | 各供应商请求和响应适配 |
| 策略创建 | `AIApps/ChatServer/src/AIUtil/AIFactory.cpp` | 注册式工厂与策略创建 |
| 对话组织 | `AIApps/ChatServer/src/AIUtil/AIHelper.cpp` | 模型调用、上下文与消息处理 |
| 消息队列 | `AIApps/ChatServer/src/AIUtil/MQManager.cpp` | RabbitMQ消息与异步存储链路 |
| 页面资源 | `AIApps/ChatServer/resource` | 网页、静态资源与配置 |

## 请求处理路径

浏览器发送HTTP请求，经服务框架解析并路由到业务Handler。聊天入口关联用户和会话，通过策略接口构造模型请求、解析响应并更新上下文；消息存储由数据库与消息队列模块协作完成。HTTP连接状态、业务会话、模型上下文和数据库消息记录是不同层次的数据。

## 主要设计

- **策略与工厂**：模型供应商的地址、请求构造和响应解析集中在策略实现，创建由工厂组织，避免业务Handler散落供应商分支。
- **连接池**：复用MySQL连接，减少重复建立连接的成本；连接持有时间、异常归还和并发使用仍需按具体调用验证。
- **异步存储**：RabbitMQ将部分消息写库工作移出前台调用路径。队列存在不等于已经具备端到端恰好一次、自动补偿或跨系统事务。
- **多会话**：按用户与会话组织上下文，调用时需要明确当前对象；容器分组本身不能替代接口权限校验。
- **工具注册**：代码包含配置化工具注册和模型决策后的工具调用路径。它不应仅凭名称被描述成完整实现了通用MCP客户端与服务端。
- **RAG适配**：现有策略包含百炼知识库相关调用；未将本地Faiss/Milvus索引、独立文档解析系统或预留接口声称为完整落地功能。

## 构建与运行依赖

当前CMake工程选择C++17，依赖包括Muduo、OpenSSL、libcurl、MySQL Connector/C++、MySQL客户端库、RabbitMQ/SimpleAmqpClient，以及图像相关的OpenCV、ONNX Runtime。

推荐在与依赖匹配的Linux环境准备服务。仓库原有CMake文件包含系统目录及库路径，实际构建前需要根据安装位置检查。

```bash
cmake -S . -B build
cmake --build build -j
```

模型访问、数据库、消息队列、资源文件及图像模型的配置需要分别提供。仓库提供代码与结构说明，不表示已经在任意新机器完成编译、联网调用或负载测试。未发布未经复测的吞吐、延迟和准确率数字。

## 工程完善方向

1. 将服务地址、模型配置和敏感参数规范为环境变量或本地配置，提供无凭据示例。
2. 梳理HTTP、数据库、模型与队列的错误状态和超时传播。
3. 针对策略选择、请求解析、会话边界及连接归还补充可重复验证。
4. 明确消息确认、失败重试和幂等键，记录前台响应与入库完成的状态区别。
5. 补充Linux依赖安装、启动顺序及配置自检。

这些条目为后续工作方向，尚不作为已完成能力。

## 许可与来源

代码保留[GPL-3.0许可证](LICENSE)和原有版权信息。上游来源为[youngyangyang04/CppAIService](https://github.com/youngyangyang04/CppAIService)。后续新增变更通过本仓库提交记录标识。
