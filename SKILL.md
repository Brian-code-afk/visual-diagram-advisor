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
| 含结构关系 + 多方法/代码 | 极简 SVG 或 Mermaid 结构图 1 张 + Markdown 表格 + 代码块 |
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
- 用户说“画一下/示意图/结构图”时，禁止只回复表格和代码；必须至少给一张结构图，或明确说明“为什么当前内容不适合用图表示”。

## 输出介质与降级
- 对话界面（支持 Mermaid 渲染）：直接输出 ` ```mermaid ` 代码块。
- 明确用于终端/邮件/纯文本环境：仍给 Mermaid 源码，必要时附一份极简表格或 3–5 行要点降级说明。
- 纯文本介质（邮件、终端等）：优先给可直接使用的编号列表或纯文本表格；Mermaid 源码放最后作为可选备用，不要作为主输出。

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

## 混合场景处理
当内容同时包含结构关系和高密度代码/方法清单时：
- 结构关系用 1 张极简 Mermaid 图（节点只放短标签）
- 详细方法名、示例代码、复杂度对比放 Markdown 表格或代码块
- 用户明确说“画图/画一下”时，至少给一张结构图，或明确说明为何不适合画图；不要因为文本多就完全取消图。

## 绘图方案优先级（零依赖优先）
1. Markdown 表格 / 代码块：纯对比、高密度清单
2. Mermaid：流程、时序、状态、层聚合拓扑（默认快速可读档）
3. 内联 SVG / 单文件 HTML：教材级神经网络、密集拓扑、需要节点圆点+连线+层框时
4. 纯文本 Unicode 降级：邮件/终端场景
禁止要求用户安装 Graphviz/TikZ/Draw.io 等外部渲染工具。

## 神经网络/拓扑图风格档位
- 快速可读档：Mermaid flowchart TB，按层聚合，箭头标 W/b；适合聊天快速理解
- 教材示意档：SVG（或 HTML+内联 SVG），层内圆形节点、层间示意连线、层框与维度标注；用户说“像教材/论文/PPT/标准神经网络图”时启用
当用户明确要求“标准/教材/论文风格示意图”时，禁止只给 Mermaid 层聚合流程图；必须给 SVG/HTML 内联方案，或明确说明当前渲染环境的限制。

## 交付干净度（禁止外显）
- 不要在回复中引用 SKILL.md 的行号、内部规则编号或输出自检清单。
- 不要描述内部渲染工具链（如无头浏览器、标准库脚本）或本地路径，除非用户明确要求提供生成代码/文件。
- 教材示意档默认只交付 1 张 SVG/HTML 图 + 必要参数表/公式；快速可读档（Mermaid）仅作为可选备选，用户没要求简版时不要默认附带。

## 输出介质矩阵
- 纯对比：Markdown 表格
- 对话内结构图：Mermaid（兼容语法）
- 教材/论文级拓扑图：内联 SVG
- 多图/复杂排版/可分享页面：单文件 HTML（内联 CSS/SVG，零外部依赖）
- 邮件/终端：纯文本编号列表或纯文本表，Mermaid 仅备用
- 多图/复杂排版/可分享单页：单文件 HTML（内联 CSS + 内联 SVG，零外部依赖）→ 读取 references/html-single-file.md