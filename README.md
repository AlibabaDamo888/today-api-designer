# today-api-designer

```yaml
skill: api-designer
repo: https://github.com/AlibabaDamo888/today-api-designer
for: Today (todayai.cn) local skill
category: coding
what: "设计 REST/GraphQL API：资源建模、版本策略、分页、错误规范、幂等与限流，产出 OpenAPI 或 GraphQL schema 草稿。"
use_when:
  - "要设计新接口或改接口"
  - "写 OpenAPI 规范"
  - "定分页、错误码、版本怎么做"
not_for:
  - "写后端业务逻辑"
  - "只查接口 bug"
triggers:
  - "帮我设计个 API"
  - "写份 OpenAPI"
  - "分页怎么做"
  - "API 怎么设计"
skill_path: ~/.today/skills/user/api-designer/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-api-designer.git ~/.today/skills/user/api-designer
commands:
  - "读 references/upstream-skill.md 的完整流程（Jeffallan/claude-skills）"
input: "业务需求或资源清单"
output: "API 设计 + OpenAPI/schema 草稿"
runtime: "纯提示词"
upstream: https://github.com/Jeffallan/claude-skills
upstream_stars: "12829"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)（2026-12-28：12829 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-api-designer.git ~/.today/skills/user/api-designer
```

「设计一套订阅管理的 REST 接口，出 OpenAPI」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/error-handling.md
references/openapi.md
references/pagination.md
references/rest-patterns.md
references/upstream-skill.md
references/versioning.md
```

## 致谢

- 上游：[Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)

## 许可证

MIT，见 `LICENSE`。
