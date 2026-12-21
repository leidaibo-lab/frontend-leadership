# AGENTS.md

## 基本协作规则

- 使用中文输出。
- 通过变更检索出关键变更信息，先看 `git status`、`git diff --stat`、`git diff --name-status`，再判断本次整理或实现范围。
- 遵守项目 Git 提交规范：`type(scope): message`。
- 不依赖具体 IDE 的 Skill 自动识别；所有 Agent 都必须主动读取本文件和 `.agents/skills/README.md`。

## Skill 主目录

- 本仓库所有可复用 Skill、规则、模板和参考材料统一收敛到 `.agents/skills/`。
- `.agents/skills/` 是唯一主资产源。新增或更新 Skill 时，只修改该目录。
- Skill 遵守两级目录：`.agents/skills/<顶级目录>/<技能目录>/SKILL.md`。
- `SKILL.md` 的 `name` 必须等于 `<顶级目录>-<技能目录>`，并补齐 `metadata.pattern`、`metadata.author`、`metadata.version`。
- 不在仓库内维护 `.cursor/`、`.trae/`、`.qoder/`、`.vscode/`、根目录 `skills/` 这些 IDE 或外部 checkout 目录。
- 如果确实需要 IDE 适配，也应由本地环境临时生成，不能反向进入仓库。

## Agent 使用流程

1. 先读取 `.agents/skills/README.md`，判断当前任务需要使用哪些 Skill。
2. 再读取对应 Skill 的 `SKILL.md`。
3. 如果 `SKILL.md` 指向 `references/`、`assets/`、`templates/`，只读取与当前任务相关的文件。
4. 输出时优先复用 Skill 中沉淀的口径、模板、清单和案例，不要重新发散一套说法。
5. 如果新增了 Skill 或引用文件，同步更新 `.agents/skills/README.md` 的索引和适用场景。
6. 规划、架构、管理方法论类讨论中，如果形成可复用共识，应主动给出“建议录入”清单；用户确认后，再写入对应 Skill。

## 常用 Skill 路由

- 面向读者的文章、分享稿、AI 实践文档与架构图文整理：读取 `.agents/skills/frontend-leadership/frontend-leader/SKILL.md` 及其 `references/management-article-writing.md`，统一执行正文视角、图文一致性和事实边界规则。
- 前端团队负责人规划、个人管理时间线与事实校验、30+ 团队治理、固定大团队与多子业务线动态扩展、纵横矩阵可经营运行系统、业务线负责人机制、AI 开发治理闭环、前端团队全栈转型、管理文章写作、多视角审稿与降 AI 味、前端负责人向产研 AI 协作架构推动者成长：读取 `.agents/skills/frontend-leadership/frontend-leader/SKILL.md`。
- 前端组织架构、业务线划分、固定大团队与子业务线负责人分层、纵横矩阵运行边界、向上汇报、组织顶层设计：读取 `.agents/skills/frontend-leadership/org-architect/SKILL.md`。
- 线上事故管理通报、P0/P1 同步 CTO、老板知情范围：读取 `.agents/skills/frontend-leadership/org-architect/references/incident-notification-levels.md`，执行规则以 `outputs/incident-response-process.md` 为准。
- 招聘、面试、绩效、1v1、人才梯队、团队稳定性、敏感反馈、高情商沟通：读取 `.agents/skills/frontend-leadership/people-culture-manager/SKILL.md`。
- 架构、基建、组件库、监控稳定性、AI 效能、质量治理、横向能力可经营机制、AI Coding 跃迁四图总览、产研组织升级、AI 实践与 Harness 工程：读取 `.agents/skills/frontend-leadership/tech-efficiency-architect/SKILL.md`。
- Skill 创建规范、目录质量校验、前端负责人文档归属整理、对话共识建议录入、AI Coding 的 Skills 场景与数量规划：读取 `.agents/skills/company-public/skill-governance/SKILL.md`。
- 中文 Mermaid 流程图的主题、布局、语义配色和可读性规则：读取 `.agents/skills/visualization/mermaid-style/SKILL.md`。
- AI 落地到真实项目的 OpenSpec/SDD 思路、proposal/spec/tasks 机制理解、模型选择：读取 `.agents/skills/company-public/wf-openspec-mode/SKILL.md`；当前 leader 项目不作为强制实践工作流。
