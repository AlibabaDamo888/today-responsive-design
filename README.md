# today-responsive-design

```yaml
skill: responsive-design
repo: https://github.com/AlibabaDamo888/today-responsive-design
for: Today (todayai.cn) local skill
category: design
what: "做响应式布局的现代做法：容器查询、流体字号（clamp）、CSS Grid、移动优先断点与组件级自适应。"
use_when:
  - "页面在手机上错位、字号怪"
  - "要写自适应组件"
  - "老用媒体查询写到崩溃"
not_for:
  - "只调颜色字体"
  - "交互反馈设计"
triggers:
  - "响应式怎么写"
  - "手机上错位了"
  - "容器查询怎么用"
  - "字号怎么自适应"
skill_path: ~/.today/skills/user/responsive-design/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-responsive-design.git ~/.today/skills/user/responsive-design
commands:
  - "读 references/upstream-skill.md 的完整流程（wshobson/agents）"
input: "布局问题或组件代码"
output: "响应式写法与代码"
runtime: "纯提示词"
upstream: https://github.com/wshobson/agents
upstream_stars: "44205"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wshobson/agents](https://github.com/wshobson/agents)（2026-12-28：44205 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-responsive-design.git ~/.today/skills/user/responsive-design
```

「这个卡片列表在手机上挤成一团，怎么改」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/breakpoint-strategies.md
references/container-queries.md
references/details.md
references/fluid-layouts.md
references/upstream-skill.md
```

## 致谢

- 上游：[wshobson/agents](https://github.com/wshobson/agents)

## 许可证

MIT，见 `LICENSE`。
