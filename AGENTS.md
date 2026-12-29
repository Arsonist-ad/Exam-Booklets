<!-- TRELLIS:START -->
# Trellis Instructions

These instructions are for AI assistants working in this project.

This project is managed by Trellis. The working knowledge you need lives under `.trellis/`:

- `.trellis/workflow.md` — development phases, when to create tasks, skill routing
- `.trellis/spec/` — package- and layer-scoped coding guidelines (read before writing code in a given layer)
- `.trellis/workspace/` — per-developer journals and session traces
- `.trellis/tasks/` — active and archived tasks (PRDs, research, jsonl context)

If a Trellis command is available on your platform (e.g. `/trellis:finish-work`, `/trellis:continue`), prefer it over manual steps. Not every platform exposes every command.

If you're using Codex or another agent-capable tool, additional project-scoped helpers may live in:
- `.agents/skills/` — reusable Trellis skills
- `.codex/agents/` — optional custom subagents

Managed by Trellis. Edits outside this block are preserved; edits inside may be overwritten by a future `trellis update`.

<!-- TRELLIS:END -->

## Exam-Booklets 开工与交接

项目仍处于 v0.1 需求阶段。先读 [需求文档](AI出题工具_项目需求文档.md) 和 [.trellis/workflow.md](.trellis/workflow.md)。前后端规范目录是模板，技术栈、许可证、模型供应商均待定。当前没有应用启动命令或产品测试套件。

即使没有技能或 Hook，也在仓库根目录执行以下检查。首次接入者先用自己的公开昵称运行 `python .trellis/scripts/init_developer.py <昵称>`。

```powershell
git status -sb
python -X utf8 .trellis/scripts/get_context.py
python -X utf8 .trellis/scripts/task.py list
```

- 核对远端 main、任务负责人、分支、未提交改动和相关 PR。每项开发任务独立分支，同一批文件同时只由一端修改。提交、推送、开 PR 与合并分别取得授权。
- 通过 .trellis/tasks/ 下对应任务的 prd.md 交接范围、依赖、验证环境、结果和下一步。区分仅本机与已发布的变更，在交接消息中给出可核实的提交号。
- 本地工作日志不参与交接。密钥、个人信息、真实课程资料与生成缓存不得提交。私有材料放在仓库外或 .local/，公开样例只用自制或获授权的内容。
- 首轮开发获批后按需求第 9 节先做自制样卷。用固定题目验证三版题号与题图一致、打印版无答案、单版修改互不影响、失败可回滚。内容校验与排版校验分别记录。