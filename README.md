## 视频复刻 Skill 套件

[查看安装说明与完整套件目录](docs/video-replica-jiangling/README.md)。三个配套 Skill 分别位于 `skills/video-replica-jiangling`、`skills/video-depth-anything` 和 `skills/qisi-video-remix`，使用者需要自行准备深度模型环境并配置个人 Quan MCP。

## Quan 故事工坊 Skill

[quan-story-studio](skills/quan-story-studio/README.md) 将历史人物口播稿、Quan 配音与配图整理成可编辑的剪映草稿。每位使用者需配置自己的 Quan MCP、API 凭据和授权参考 MP3。技能提供本地预检，缺少个人配置时会停止生成。

[查看鲁班打磨报告](docs/quan-story-studio/LUBAN_REPORT.md)。

## 江陵素材到 Skill 工作流

[jiangling-source-workflow](skills/jiangling-source-workflow/README.md) 是素材到 Skill 的分阶段编排层：把视频、公众号文章、播客或长文安全接入已有采集与蒸馏能力，通过来源完整性闸门与人工检查点后，交付可验证的 Skill。它复用平台读取、`video-downloader`、`cangjie-skill` 与素材工作台，不重复实现采集或蒸馏算法。
