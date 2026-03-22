📊 项目核心大纲：企业级主动式 AI 数据智能看板
(Proactive AI-BI Dashboard)

🎯 一、 项目定位与核心目标
研发角色： 前端主导，全栈落地（前端 Vue 3 深度 + 后端 NestJS 广度 + AI 架构思维）。

业务目标： 解决传统企业（以电商场景为例）中“业务人员不懂 SQL、数据查询滞后、传统 BI 看板被动且死板”的痛点。

技术愿景： 打造一个支持自然语言查询、流式动态图表渲染，并具备后台智能巡检与主动预警能力的 AI 智能体看板。

💡 二、 核心业务场景（沙盒模拟）
数据底座： 采用 Kaggle 开源真实电商销售数据集，构建 orders（订单表）宽表。

用户画像： 缺乏技术背景的电商运营/店主。

核心故事线： 用户用大白话提问 -> AI 自动查库分析 -> 动态渲染可视化图表 -> 设定监控规则 -> 系统后台自动巡检并推送异常。

⚙️ 三、 核心功能模块划分
模块 1：前端纯净数据接入 (Data Ingestion)
大文件处理： 基于 Vue 3 和 Element Plus 实现拖拽上传，引入 SheetJS 和 Web Worker 在浏览器端进行多线程解析，避免主线程卡顿。

动态映射 UI： 提供可视化界面，允许用户将 Excel 表头与数据库标准字段（Schema）进行动态连线匹配。

模拟数据流： 后端配置 Cron 定时任务，每日自动注入新订单数据，保证看板鲜活性。

模块 2：自然语言转可视化分析 (Chat-to-BI)
意图识别与大模型调用： 接收前端自然语言，结合数据库 Schema 拼接 Prompt。

Text-to-SQL 闭环： 大模型生成 SQL -> 后端查询数据库 -> 大模型二次生成图表配置 (JSON) 与业务洞察。

流式动态渲染（前端核心）： 利用 SSE (Server-Sent Events) 接收数据流，Vue 3 动态解析大模型返回的 JSON，实时渲染 Echarts 组件和 Markdown 报告。

模块 3：主动式智能预警 (Proactive Agent)
规则记忆： 提取用户的监控诉求（如：“每天监控退货率”），存入订阅规则库。

静默巡检： NestJS 后台定时任务拉取数据，调用大模型进行异常判定。

实时推送： 发现异常后，通过 WebSocket 向前端全局消息中心推送包含“微型 Echarts 缩略图”的预警卡片，实现“数据找人”。

🏗️ 四、 全栈架构与技术选型
前端主战场 (Vue 3 生态)：

框架：Vue 3 (Composition API) + TypeScript + Vite

状态管理：Pinia (分模块管理 User, Chat, Notification)

组件库与图表：Element Plus + Echarts

核心设计：抽离 useAiChat、useDynamicChart 等 Composables 实现逻辑复用。

中间层 / BFF (Node.js 生态)：

框架：NestJS (发挥其模块化、依赖注入的架构优势)

数据库交互：Prisma ORM + PostgreSQL / MySQL

AI 接入层：

大模型 API：OpenAI / 智谱 / DeepSeek 等（采用适配器模式，支持随时切换）。

🚀 五、 面试高光亮点（架构师思维展示）
深度实践 SDD (Schema-Driven Development)：

底层：以 Prisma Schema 作为单一事实来源，抹平前后端类型鸿沟。

前端：利用 Schema-Driven UI 思想，实现复杂导入表单的动态渲染。

AI 层：强制大模型使用 结构化输出 (Structured Outputs)，通过注入 JSON Schema 彻底解决 AI 幻觉导致的图表渲染崩溃问题。

纵深安全防御体系 (Defense in Depth)：

针对 Text-to-SQL 场景的 Prompt 注入风险，设计三道防线：

数据库层： 配置极其严格的只读权限账号。

后端层： 编写拦截器（Interceptor）使用正则/AST 校验危险 SQL 指令（如 DROP/DELETE）。

提示词层： 敏感字段脱敏与强指令约束。

多模态网络通信治理：

普通交互使用 Axios (HTTP)；流式对话使用轻量级 SSE；后台主动预警使用 WebSocket，展现对网络协议适用场景的精准把控。
