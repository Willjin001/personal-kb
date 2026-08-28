---
type: index
owner: WEI JIN
updated: 2026-08-21
---

# 我的通用知识库（单一真相源）

这是"关于我"的唯一权威来源。其他所有 AI 工具里的知识库都是它的**下游副本**——只从这里往外推，不反向编辑。

## 结构
- `about-me.md` — 身份、背景（稳定，敏感度中）
- `preferences.md` — 工作/沟通/决策偏好（"更了解我"的核心）
- `style-guide.md` — 我要什么样的输出（可直接进 system prompt）
- `glossary.md` — 我的专有名词
- `projects/*.md` — 每个在做的项目一个文件（会过期，需定期刷新）

## 分发原则
1. **稳定 + 低敏感**（preferences / style-guide / glossary）→ 可推送到任何平台的原生知识库。
2. **中敏感**（about-me / projects）→ 优先只留在我自己控制的通道（MCP / 本地），谨慎推第三方。
3. **低稳定**（projects）→ 哪个平台的知识库不好刷新，就不要推，避免给出"过期的我"。

## 接入方式（已联网核实 2026-08-21）

核实结论：MCP 支持面比预期广，"真·统一后端"这条路是通的。
核心做法 = 搭**一个远程（HTTP）MCP 知识库服务器**暴露本目录（文件读取 + 检索），三个工具直接实时接入；z.ai 用它的知识库 API 做推送同步。

| 工具 | MCP 客户端 | 原生知识库/检索 API | 计划接入方式 |
|------|-----------|--------------------|-------------|
| Multica | 是 | — | MCP 实时接入 |
| AIonUI | 是（一次配置、全 agent 共享） | 本地知识库 | MCP 实时接入（最省事） |
| 扣子 Coze | 是（Coze 空间，支持 HTTP MCP 端点） | 有，文档上传 + OpenAPI | 首选 MCP；或 OpenAPI 推送到原生库 |
| z.ai / 智谱 BigModel | 其 agent 平台 MCP 客户端能力不明确 | 有 Knowledge Base API（上传+检索） | 用 KB API + 同步脚本推送 |

### 因此推荐架构
1. 本目录 = 单一真相源。
2. 一个**远程 MCP server**（HTTP，可托管在 Cloudflare Workers 等）暴露本目录。
3. Multica / AIonUI / Coze 空间 → 直接把这个 MCP server 加进去，实时读取，源一改全同步。
4. z.ai → 写一个小脚本，把稳定+低敏感的文件（preferences / style-guide / glossary）通过 z.ai Knowledge Base API 推上去；源更新时重推。
5. 敏感文件（about-me / projects）只走自控 MCP 通道，不推第三方原生库。
