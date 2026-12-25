# muse-model-workbench

多模型工作台的设计规格：在一个界面里直接调用多个大模型（Muse / Gemini / GLM），或把大任务拆分给多个模型分工合作、最后汇总。

> 说明：本项目最初实现为 Muse 的 Space（托管网页应用），源码在平台内。本仓库是完整的设计规格与复刻指南。配套的模型调用脚本见 muse-gemini-connector 与 muse-glm-connector。

## 两种模式

### 直接调用

- 选模型与变体（Muse；Gemini 4 系列如 gemini-4-carbon / neon / hydrogen / helium；GLM 如 glm-5.4 / glm-5.3-flash），输入任务派活。
- 可带上下文追问，形成连续对话。
- 每次调用标注实际使用的模型，保留历史，可重试、删除、复制结果。

### 分工合作

- 用户给一个大任务，内置 AI 先拆成 2–5 个子任务，分配给不同模型并行执行。
- 子任务全部结束后，汇总子任务自动解锁，由 Muse 把各产出（含失败说明）汇总成最终结果。
- 界面展示每个子任务是谁做的、状态与产出。

## 架构：任务队列模式

关键约束：空间服务器拿不到外部 API 密钥，不能直连 Gemini/GLM。因此采用队列架构：

```
用户 ──提交任务──> 空间（任务队列 + 状态 + 历史）
                     │ listPendingTasks
                     ▼
              主 agent（轮询，如每 2 分钟）
                     │ 真实调用 Gemini / GLM / 自行完成
                     │ writeResult 回写
                     ▼
              空间界面自动刷新状态与结果
```

- 状态机：排队中 → 执行中 → 已完成 / 失败；分工模式另有「等待汇总」。
- 界面文案诚实说明任务在后台执行、需要等待，不假装实时直连。

## 数据模型

- `tasks`：id、mode（direct/teamwork）、prompt、target_model、status、result、actual_model、parent_id（追问/汇总关联）、created_at、updated_at。
- `subtasks`：id、task_id、title、assignee_model、prompt、status、result、is_summary。

## 接口（actions）

| 接口 | 用途 |
| --- | --- |
| `submitDirect` | 提交直接调用任务入队 |
| `submitTeamwork` | 提交大任务，内置 AI 拆分子任务并分配模型 |
| `listTasks` | 列出任务历史与状态（界面用） |
| `listPendingTasks` | 列出待执行任务/子任务（主 agent 轮询用，含上下文） |
| `updateTaskStatus` | 领取任务/更新状态 |
| `writeResult` | 回写结果或失败原因，记录实际模型；子任务齐后解锁汇总 |
| `retryTask` / `deleteTask` | 重试 / 删除 |

## 模型路由策略

- Gemini 只用 Gemini 4 系列，按难度切换：小任务轻变体，难任务旗舰 carbon。
- GLM 小任务用 flash 变体，难任务用旗舰。
- 拆分时按子任务性质分配：如行程规划、美食、预算分别给不同模型，汇总固定由 Muse 做。

## 复刻指南

1. 建 tasks / subtasks 两张表，实现上表接口与状态机。
2. 拆分用任意模型生成结构化子任务清单（标题、分配模型、子提示词）。
3. 写一个轮询执行器（cron 或常驻进程）：拉待执行任务 → 调对应模型 API → 回写结果。
4. 前端：模式切换、模型选择、任务卡片流、状态自动刷新。

## 安全说明

- 工作台含全部任务提示词与结果，**不要公开分享链接**；队列接口能触发消耗额度的外部调用，必须只对主人开放。
- 外部模型调用消耗各自额度，可能产生费用；界面标注模型便于对账。

## 许可证

MIT，见 [LICENSE](LICENSE)。
