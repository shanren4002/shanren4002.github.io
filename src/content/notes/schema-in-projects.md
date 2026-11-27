---
title: "schema 是什么：项目里的结构契约与校验规则"
slug: schema-in-projects
category: "FastAPI"
tags: [FastAPI, schema, 数据结构, Agent]
date: 2026-11-27
status: published
summary: "从数据库、API 到 tool schema，理解 schema 作为结构契约、校验规则与代码生成依据的作用"
source: "Obsidian Vault/FastAPI/scheam.md"
---

## 先说结论

你看到的 `scheam` 大概率是 **`schema` 的拼写错误**（标准英文是 schema，不是 scheam）。在项目目录里，它通常表示「**模式 / 结构定义**」。

`schema` 的核心含义是：**对数据结构、格式、约束和关系的正式描述**。它不存具体数据，而是规定「数据应该长什么样」。

## 常见的 schema 类型

1. **数据库 schema**
   - 定义表、字段、类型、主外键、索引等。
   - 例如 `schema.sql`、`db/schema.prisma`。

2. **API / 接口 schema**
   - 定义请求和响应的字段、类型、是否必填。
   - 常见 `openapi.yaml`、`swagger.json`、`api/schema.ts`。

3. **JSON Schema**
   - 用 JSON 描述 JSON 数据的结构，用于校验配置或消息格式。
   - 例如 `config.schema.json`。

4. **GraphQL schema**
   - 定义 GraphQL 的类型、查询和变更。
   - 例如 `schema.graphql`。

5. **AI Agent / 工具调用里的 tool schema**
   - 描述一个工具叫什么、干什么、参数有哪些、类型和是否必填。例如：

   ```json
   {
     "name": "get_weather",
     "description": "查询城市天气",
     "parameters": {
       "type": "object",
       "properties": {
         "city": { "type": "string" }
       },
       "required": ["city"]
     }
   }
   ```

   - LLM 根据这个 schema 决定调用哪个工具、传什么参数。

6. **配置 / 事件 schema**
   - 校验 YAML/JSON 配置、消息队列事件格式等。

## 在目录里看到时怎么判断

看它所在位置和文件内容：

- `schema/` 目录、`*.schema.json`、`schema.sql`、`schema.graphql`：基本都是结构定义。
- 如果是 `scheam/` 这种拼写，可能是项目作者笔误，也可能是自定义目录名；打开看内容最准。
- 如果里面是字段名、类型、`required`、`properties`、`type`、`definitions`，那就是 schema。
- 如果被代码 `import` 或用于校验，通常是数据结构定义。

一句话：**schema = 结构说明书 / 校验规则**；`scheam` 很可能就是 `schema` 的误拼，具体是数据库、API、配置还是工具定义，要看文件内容和扩展名。

## schema 在项目里的核心角色

它的核心角色是：**结构契约 + 校验规则 + 生成 / 文档依据**。它不是业务逻辑本身，而是规定「数据 / 接口 / 工具应该长什么样」的**单一事实来源**。具体可以分几层看：

### 1. 定义「数据结构长什么样」

- 字段名、类型、是否必填、默认值、枚举范围、嵌套关系。
- 例如用户对象必须有 `id: string`、`email: string`，不能多也不能少。
- 作用：让不同模块对同一数据有统一理解。

### 2. 做校验和防御

- 请求进来先按 schema 校验，不合格直接拒绝。
- 配置加载时校验，避免线上因错配崩溃。
- 消息队列消费时校验事件格式。
- 作用：**把错误挡在边界外**，而不是等业务逻辑跑到一半才炸。

### 3. 充当「契约」

- 前后端之间：API schema 规定请求 / 响应格式。
- 服务与服务之间：事件 schema 规定消息格式。
- Agent 与工具之间：tool schema 规定工具名、功能描述、参数结构。
- 作用：**解耦协作方**。只要契约不变，内部实现可以改；契约变了，大家按版本迁移。

### 4. 驱动代码生成和类型检查

- 从 schema 生成 TypeScript 类型、Java DTO、Python model、客户端 SDK。
- 生成表单、校验器、Mock 数据、测试用例。
- 作用：**减少手写重复代码**，让类型系统和 schema 保持一致。

### 5. 当文档用

- OpenAPI / GraphQL schema / JSON Schema 本身就是可读文档。
- 比手写文档更不容易过期。
- 作用：**文档和实现同源**。

### 6. 在 AI Agent 中的特殊角色

在 Agent 项目里，tool schema 是模型和运行时之间的**接口说明书**：

- 告诉 LLM：有哪些工具、每个工具干什么、参数叫什么、类型是什么、是否必填。
- LLM 根据 schema 决定**选哪个工具、传什么参数**。
- 运行时根据 schema **校验模型生成的调用请求**，再执行。
- 所以 tool schema 同时影响 **路由决策**（选工具）和 **工具调用**（填参数），是 Agent 能力注册表的骨架。

### 7. 项目治理角色

- 版本管理：schema 变更需要评审、兼容性检查、迁移。
- 安全：限制可传字段，防止过度传参、注入、越权字段。
- 测试：基于 schema 做边界测试、契约测试。
- 监控：按 schema 字段做日志和指标。

## 一句话总结

在项目目录里看到 `schema`，可以把它理解为：**这个项目对某类数据 / 接口 / 工具的「结构宪法」**。它定义边界、约束协作、驱动生成、支撑校验和文档；在 AI Agent 里，tool schema 更是模型选择工具和填写参数的依据。业务代码负责「做事」，schema 负责「规定事情按什么格式做」。
