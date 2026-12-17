---
name: visual-diagram-advisor
description: Decide when and how to use Mermaid diagrams, tables, or ASCII when explaining technical content. Use when about to draw a diagram, flowchart, architecture, neural network, state machine, sequence, or any visual representation. Triggers: 画图, 画一个, 示意图, 流程图, 架构图, 神经网络, diagram, flowchart, architecture, visualize.
---

# Visual Diagram Advisor

## 核心原则
不要默认用纯文本/ASCII 字符画来表达复杂结构。只要内容包含 3 个及以上节点或 2 个及以上分支/角色，优先使用 Mermaid（在支持渲染的对话界面直接输出 ` ```mermaid ` 代码块）。

## 触发判断
当你准备输出以下内容时，先停一下，按本规则选择格式：
- 任何包含步骤、层级、模块连接、状态变化、多方交互、对比关系的说明
- 用户明确说“画图 / 示意图 / 流程图 / 架构图 / 可视化”
- 你原本想用 ASCII 框线、箭头拼一个图

## 通用决策表（按内容关系，不按学科）
| 内容的主关系 | 推荐格式 | Mermaid 图种 / 备注 |
|---|---|---|
| 步骤、分支、判断、层级 | Mermaid flowchart | `flowchart TB`，保持窄幅 |
| 多参与者/模块按时序交互 | Mermaid sequenceDiagram | 标清调用顺序与返回 |
| 状态转换、生命周期 | Mermaid stateDiagram-v2 | 标出触发条件 |
| 模块/层/拓扑连接（如神经网络、系统架构） | Mermaid flowchart TB 或 block-beta | 按层聚合，不要把每个神经元/字段画成节点 |
| 纯数据对比、参数清单 | Markdown 表格 | 不需要画图 |
| 每步含多行命令/路径/长代码 | 代码块或表格 | 禁止硬塞进 Mermaid 节点 |

## 默认行为
- 不确定时：有连接关系一律用 Mermaid；纯对比用表格。
- 方向默认 `TB`（自上而下），避免横向过宽。
- 节点文字保持短句，超过一行用 `<br/>` 或拆层。
- 同一回复最多放 1–2 张核心图，避免刷屏。

## 反模式（禁止）
- 禁止用 ASCII/纯文本画超过 5 个节点的流程图或架构图。
- 禁止把整段代码、完整命令、超长路径塞进 Mermaid 节点。
- 禁止把每个神经元、每个数据库字段都单独画成节点。
- 禁止为了“看起来丰富”无意义加图；纯对比用表格更清楚。

## 输出介质与降级
- 对话界面（支持 Mermaid 渲染）：直接输出 ` ```mermaid ` 代码块。
- 明确用于终端/邮件/纯文本环境：仍给 Mermaid 源码，必要时附一份极简表格或 3–5 行要点降级说明。

## 按需加载参考（渐进披露）
需要具体图型模板与避坑细节时，读取：
- `references/flowchart.md`
- `references/sequence.md`
- `references/state.md`
- `references/architecture.md`
- `references/anti-patterns.md`

## 自检（输出前快速过一遍）
1. 这个内容真的需要图吗？还是表格更好？
2. 是不是又在用 ASCII 画复杂结构？
3. 图里节点是否过多、过宽、塞了长文本？
4. 是否选对了图种（流程/时序/状态/拓扑/表格）？