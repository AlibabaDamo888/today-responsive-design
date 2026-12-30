---
name: responsive-design
description: "做响应式布局的现代做法：容器查询、流体字号（clamp）、CSS Grid、移动优先断点与组件级自适应。用户说「响应式怎么写」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# responsive-design（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：页面在手机上错位、字号怪
- **用**：要写自适应组件
- **用**：老用媒体查询写到崩溃
- **不用**：只调颜色字体
- **不用**：交互反馈设计

## 怎么做

1. 先看内容自然断点再定断点，别背设备尺寸。
2. 组件级自适应优先用容器查询（container-type + @container）。
3. 字号用 clamp() 流体缩放，配合最小/最大。
4. 大结构用 Grid + minmax/auto-fit；移动优先写样式，逐级增强。

## 规则

- 能用流式和容器查询就不用媒体查询。
- 图片设 max-width:100%、高度自适应。
- 检查触控目标大小与溢出。
