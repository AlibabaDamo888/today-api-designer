---
name: api-designer
description: "设计 REST/GraphQL API：资源建模、版本策略、分页、错误规范、幂等与限流，产出 OpenAPI 或 GraphQL schema 草稿。用户说「帮我设计个 API」时用。"
metadata:
  version: "today.1"
  today:
    category: coding
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# api-designer（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要设计新接口或改接口
- **用**：写 OpenAPI 规范
- **用**：定分页、错误码、版本怎么做
- **不用**：写后端业务逻辑
- **不用**：只查接口 bug

## 怎么做

1. 清需求：资源、角色、调用方、量级。
2. 资源建模：用名词、合理层级、少动作动词；定方法（REST/GraphQL）。
3. 定约定：命名、分页（游标/页码）、过滤排序、错误结构、状态码、版本策略、幂等与限流。
4. 出 OpenAPI/schema 草稿与示例，列待定项。

## 规则

- 约定一致，不混风格。
- 破坏性变更必须给版本方案。
