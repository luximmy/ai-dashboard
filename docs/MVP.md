# 🚀 AI 数据看板 MVP (V1.0) 需求文档

## 一、 MVP 核心目标 (Objective)

剥离一切外围业务逻辑，用极简的前后端代码，**彻底跑通从“自然语言输入”到“动态图表渲染”的 Text-to-Chart 核心技术闭环**。
同时，初步验证 **SDD（规范驱动开发）** 思想在 AI 格式化输出及前端动态组件渲染中的可行性。

## 二、 核心边界 (Scope) —— 坚决不做的事

为了保证在最短时间内出成果（建议开发周期：3-5 天），V1.0 版本**严格禁止**开发以下功能：

- ❌ **不做任何文件导入：** 不写 Excel/CSV 拖拽和解析代码。
- ❌ **不做后台主动巡检：** 不写定时任务（Cron）和 WebSocket 预警推送。
- ❌ **不做多轮对话记忆：** AI 不用记住上一句话，每一次提问都是独立的（单轮对话）。
- ❌ **不做用户系统：** 不做登录、注册、鉴权机制。

## 三、 核心功能需求 (Functional Requirements)

### 3.1 极简数据准备 (Database & Mock Data)

- **需求：** 在 MySQL 或 PostgreSQL 中，手动创建一张 `orders`（订单表）宽表。
- **字段约定：** 包含 `id`, `product_name`, `category`, `price`, `quantity`, `total_amount`, `order_date`, `region`。
- **动作：** 纯手工或通过简单 SQL 脚本，直接向表内插入约 50-100 条测试数据。

### 3.2 前端交互界面 (Vue 3 UI)

- **需求：** 搭建一个极简的、类似 ChatGPT 的对话页面。
- **组件拆分：**
  - `ChatInput`: 底部输入框，包含一个发送按钮。
  - `MessageList`: 占据主体区域，区分“用户消息”和“AI 消息”的 UI 样式。
  - `DynamicChart`: 一个能接收 JSON 数据并渲染为 Echarts 的通用容器组件。

### 3.3 后端核心接口 (NestJS API)

- **需求：** 提供一个 `/api/chat` 的 POST 接口。
- **入参：** `{ "message": "用户的自然语言提问" }`
- **出参逻辑：** 接收提问后，与预设的系统提示词（System Prompt，包含表结构和强制 JSON 输出规范）拼接，调用大模型 API。

### 3.4 规范驱动的 AI 交互 (Core Logic - SDD)

- **需求：** 强制大模型以固定的 JSON 结构返回图表配置。
- **输出契约 (Schema)：** AI 的返回结果必须严格符合以下结构：
  ```json
  {
    "analysis": "这里是给用户的文字分析总结...",
    "chartData": {
      "type": "pie", // 或 bar, line
      "title": "各品类销售额占比",
      "series": [
        { "name": "3C数码", "value": 15000 },
        { "name": "服装", "value": 8000 }
      ]
    }
  }
  ```
- **前端渲染动作：** Vue 3 拿到这个 JSON 后，将 `analysis` 渲染为纯文本，将 `chartData` 喂给 Echarts 组件动态成图。
  _(注：为降低 MVP 难度，此版本可先跳过真实的 Text-to-SQL 查库步骤，让大模型直接基于 Prompt 里自带的极少量示例数据“捏造”一份符合规范的图表 JSON 即可，跑通渲染链路是第一要务。查库逻辑可放在 V1.1 加)_

## 四、 MVP 验收标准 (Acceptance Criteria)

当满足以下条件时，宣告 MVP 阶段性胜利：

1. 用户在前端输入：“给我看一眼各品类的销售额对比”。
2. 后端成功调用大模型，大模型没有输出任何多余的废话，只输出了符合 Schema 规范的 JSON 数据。
3. 前端 Vue 3 成功解析 JSON，并在对话框下方无报错地渲染出一个 Echarts 图表（如饼图或柱状图）。
