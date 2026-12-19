# /req-implement 压缩后速查卡

上下文被压缩后，读本卡加方案文件“实现记录”里的“进度”小节，就够接着做；不要重读整份 SKILL.md、execution-tier.md、test-first-scope.md（它们合计约 40KB，重读一次的新写入就要几十 k token）。需要某一节的细则时，用 `grep -n '^##\|^###' ${CLAUDE_SKILL_DIR}/SKILL.md` 找行号，再 Read 那一段（offset、limit）。

## 不变的约定

- 测试文件只由子代理写和改，你只写业务代码；不提交、不推送、不装依赖（项目规则另有规定的除外）。
- 子代理看不到对话：每次调用都要把方案路径、实现基准、改动文件清单、要处理的条目写进简报或调用文字。
- 子代理按“子代理调用原则”新开，不用 SendMessage 续用，除非是接着做被“需要用户协助”卡住的那一次任务。
- 本命令不运行完整检查、不运行 E2E（RED 阶段的目标用例除外）、不启动浏览器。
- 同一份代码上同一条命令只跑一次：跑之前先看“运行记录”，跑过且之后没改过相关文件的，引用结果。
- 档位和审核轮数以“进度”小节为准；A、B 档审核最多 2 轮，C 档 1 轮。

## 按“进度”小节的位置接着做

| 进度停在 | 接着做 |
| --- | --- |
| 第一步 | 确认实现基准是否已写进方案；没有就补 |
| RED 阶段 | 看 `briefs/…/red/` 有没有快照；有则 RED 已完成，进入业务代码 |
| 业务代码 | 对照任务清单继续；每完成一个任务更新“进度” |
| 补测试 | 新开 `req-test-runner`（“编写并运行”），简报写明改动文件与要点 |
| 自检 | 跑 RED 测试文件（确认 GREEN）+ typecheck；补写测试的结果引用子代理报告，报告后没改代码就不重跑；把测试文件与 `red/` 快照 diff；结果记入“运行记录” |
| 审核 | 先生成 `review-input.patch`，再新开 `req-code-reviewer`；不要续用上一个审核员 |
| 修复 | 业务代码自己改；测试问题合并后新开 `req-test-runner`（“按审核意见修正”）；每轮修复后自检一次，子代理刚跑过的测试不重跑；按阈值决定复审 |
| 测试计划 / 报告 | 读 `${CLAUDE_PLUGIN_ROOT}/references/implement-report.md` |

## 另外两份按需读取的文件

- 带 `--auto`：重新读 `${CLAUDE_PLUGIN_ROOT}/references/unattended-mode.md`。
- 在 worktree 中，或遇到需要用户协助：读 `${CLAUDE_PLUGIN_ROOT}/references/implement-assist.md`。
- 可用技能中有 karpathy-guidelines 时，写业务代码前重新加载它。
