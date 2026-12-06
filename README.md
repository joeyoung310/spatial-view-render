# spatial-view-render

Agent Skill：根据同一方案的固定机位视图或推断正投影底图，生成 Plan / Section / Elevation / AXO / Perspective 的真实城市建筑摄影表现图。

## 目录结构

```
.agents/skills/spatial-view-render/
├── SKILL.md                  # Skill 定义：YAML Frontmatter + 条件—动作—完成证据流程
└── references/
    └── lock-list.md          # A1–A10 锁定对象清单（最终语义口径）
```

遵循 Agent Skills 规范：`<skill-name>/SKILL.md`，`name` 与目录名一致，`description` 写明触发任务与排除任务。

## 本仓库范围

本仓库**仅包含 Skill 本体**。`SKILL.md` 中引用的 `examples/`、`scripts/`、`tests/`、`records/`、`assets/` 属于配套的课程提交仓库（本地交付），**未包含在此仓库**；这些引用仅用于说明调用上下文，不是本仓库内的可访问文件。

## 关键约束（A1–A10 摘要）

- **红色结构 = 架空高架桥 / 环形匝道**：必须有明显离地高度、桥墩、坡度与护栏；严禁画成贴地铺装、飘带或地面动线。
- **深色地面 = 城市车行马路**：深灰沥青、白色车道线、路缘石；严禁改成浅色广场铺装。
- 建筑立面须有清晰窗格；马路上有尺度准确、车轮接触路面的车辆，并有人物。
- 画面四边由真实城市街区填满，不留空白雾面、白边或孤立模型底板。
- 真实建筑摄影质感：自然天空、材质风化、方向一致的长阴影、细微颗粒；避免 CG 塑料感与平台水印。

完整清单见 `references/lock-list.md`。

## 诚信边界

本 Skill 是 **instruction-only**：它本身不生成图片，必须由真实图像工具产出 PNG；缺源图或工具不可用时必须停止并报告阻塞，不得把提示词文本当作图像成果。

当前项目只有一张透视图，因此 Plan / Section / Elevation / AXO 为**推断补全**，Section 为剖切式表现而非严格模型正投影剖面；周边城市街区为**生成式环境补全**。本 Skill 不声称拥有 Rhino 模型、Rhino MCP 或渲染器权限，也不写入任何 API Key 或账户凭证。

## 使用

见 `SKILL.md` 第 11 节「显式调用示例」。跨图一致性按 A1–A10 锚点判定，不保证逐像素一致。
