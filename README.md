# gov-video-2027
# gov-video-2027

2027 羊年主题政府单位大屏背景视频制作 · 任务下发 / 进度跟踪 / 成果验收

> 建议设为 **Private（私有）**：政府单位素材与需求不宜公开。

## 仓库用途

- **任务下发**：每条制作需求对应一个 Issue，用统一模板填写需求、素材范围、约束。
- **进度跟踪**：WorkBuddy 在 Issue 评论区按里程碑更新（分镜确认 → 素材生成 → 初剪 → 终版）。
- **成果验收**：交付物以 PR 或 Release 形式提交，按 Issue 中的验收清单逐项核对后关闭。

## 建议标签（Labels）

| 标签                   | 用途        |
| -------------------- | --------- |
| `task:video`         | 视频制作类任务   |
| `status:backlog`     | 待下发       |
| `status:in-progress` | 制作中       |
| `status:review`      | 待审核       |
| `status:done`        | 已验收       |
| `gov-style`          | 党政视觉风格    |
| `display-wall`       | 大屏播放      |
| `zodiac-2027`        | 2027 羊年主题 |

## 建议目录结构

```
/
├── issues/                 # 任务 Issue（在 GitHub Issues 中管理）
├── briefs/                 # 需求与素材清单文档
├── assets/                 # 提供的素材（LOGO、字体、文案、参考）
├──生成的素材/                # WorkBuddy 生成的视觉素材
├── output/                 # 成片（主版本、循环版、适配备用版）
└── docs/                   # 参数说明、授权说明、验收记录
```

## 工作流

1. 新建 Issue，粘贴 `2027羊年大屏背景视频_Issue草稿.md` 内容，补全 `【待填写】` 字段。
2. 打上 `task:video` + `status:backlog` 标签，指派给制作方。
3. WorkBuddy 领取后更新为 `status:in-progress`，按里程碑在评论区同步。
4. 交付物提交后更新为 `status:review`，需求方按验收清单核对。
5. 通过后更新为 `status:done` 并关闭 Issue；不通过则在评论中列问题，回到制作中。
