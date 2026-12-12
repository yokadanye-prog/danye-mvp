---
name: jiangling-source-workflow
description: Coordinate source acquisition, completeness checks, Cangjie distillation, and Workbench handoff when a user wants to turn a video, article, podcast, or other long-form source into reusable Skills. Routes work to existing platform readers, video-downloader, and cangjie-skill instead of duplicating them.
---

# 江灵素材到 Skill 工作流

把用户给出的素材链接或文本，安全、可追溯地接入已有采集与蒸馏能力；确保来源文本足够、每阶段产物真实存在，再交付可验证的 Skill。你是编排层，不是新的采集器、ASR 引擎或蒸馏算法。

## 何时使用

- 用户要把视频、公众号文章、播客、课程或长文获取后继续蒸馏成 Skill。
- 用户要求从素材流程工作台接力，或从中断的蒸馏任务续跑。
- 用户希望确认某个来源能否进入 cangjie 流程，并需要明确缺失项与下一步。

单纯搜一条内容、总结短文或只问工具用法时，不强行启动整条流水线；转交相应能力并只完成用户要求的阶段。

## 执行方式

### 1. 识别意图与续跑状态

1. 提取用户给出的 URL、文件、标题/作者/发布时间、期望用途和已有输出位置；已提供的信息不要重复询问。
2. 若用户说“继续”，先读取本轮已有的 `PIPELINE_STATE.md`、`WORKFLOW_RUN.json` 或 `workflow-runs/<run-id>/run.json`，从首个未完成阶段续跑，不重建已完成产物。
3. 新素材建立独立 run；不要把一条素材的 Bundle、缓存或压力测试结果套到另一条素材上。
4. 按 [source-routing.md](references/source-routing.md) 选择获取方式；若目标是纯素材获取，不擅自推进蒸馏。

### 2. 采集并通过来源完整性闸门

1. 公开网页优先用当前可用的原生读取能力；缺正文或用户要求站内读取时再用 `agent-reach`。视频媒体与字幕/ASR 走 `video-downloader`；公众号文章走当前工作台的文章采集路径。
2. 保存可追溯元信息：来源 URL/ID、标题、作者、发布时间（可获得时）、采集时间、原文或字幕文件路径。视频内容以时间戳/字幕线索定位；图文内容保留图片路径及文字来源。
3. **不要把摘要、标题、文案、字幕轨道列表或局部 OCR 当成全文。** 核对实际正文/字幕/转写内容，说明缺口，并判断它是否足以支持阶段 0。
4. 如果全文不可读、OCR/ASR 未完成、来源元信息缺失到无法审计，或不同来源的文本互相冲突，停止在采集阶段；说明缺什么、如何补齐。不要凭标题或记忆蒸馏。
5. 云端语音转写和云端视觉分析是两种不同授权。按 `video-downloader` 要求选择 ASR 后端；视觉分析先展示准确上传范围并取得本轮明确许可。用户同意下载不等于同意上传音频、帧或视频。
6. 公众号图片文字未完整时，请用户补交 OCR/人工转写并确认完整性；确认前不放行阶段 0。视频号当前只按实验路径处理，ASR 未完成时不得声称来源稿或蒸馏已完成。

### 3. 运行 Cangjie 阶段并保留人工检查点

1. 只有通过来源完整性闸门后，才调用 `cangjie-skill`。它消费可核验文本，不负责下载、ASR、OCR 或视频视觉理解。
2. 严格遵守 cangjie 的阶段定义、原文定位、三重验证、晋级门、六段能力卡、压力测试及编译校验；每阶段展示实际产物与未解决缺口。
3. 阶段 0 的整篇理解交用户确认后再提取。阶段 1.5 展示 verified / reference / needs_review / rejected 及理由；用户确认候选后再进入晋级与构卡。
4. 不把作者效果宣称当作实测；原文案例、合成演练和本机实测分别标注。执行卡必须有具体输入、动作、输出、完成判据和卡住时的补救方式。
5. single/pack 等输出模式遵循 cangjie 的评估；安装到本地 Skill 目录、覆盖现有文件、发布或改动工作台前，取得用户对该具体动作的授权。

### 4. 使用工作台时的操作约定

阅读 [workbench-guide.md](references/workbench-guide.md)。工作台阶段按输入/输出契约逐步交接，先查看“看产物”里的实际文件，再推进。失败、partial、pending 或只有空壳文件均不算完成；在当前 run 内修复/重试，不要通过切换界面状态伪造完成。

工作台当前实际顺序是“编译 → 压力测试 → 安装”，因为测试针对本轮实际编译产物；cangjie 的阶段编号与工作台 UI 的执行顺序不是同一套编号。以对应执行入口的依赖关系为准，不重排或跳过检查。

发布或修改本 Skill 后，按 [acceptance-checks.md](references/acceptance-checks.md) 回放代表场景；把每项标成通过/失败/未测，并保留真实执行证据。

### 5. 汇报与交付

每次推进后用简短阶段记录汇报：

- 当前阶段及状态：done / partial / blocked / pending。
- 本阶段真实输出文件及其路径；如无产物，明确写明。
- 来源完整性与证据范围；哪些事实来自原文，哪些来自模型/人工推断。
- 下一步需要的用户确认、授权、依赖或补充材料。

只有编译、压力测试和安装判据都实际通过，才称为已交付；“下载成功”“有一个 Markdown 文件”或“工作台显示绿色”本身不能代表整条流程成功。

## 必须暂停的情况

- 原文不可访问，或可见正文/字幕不足以支撑整篇理解。
- 视频 ASR 处于 skipped、pending 或 failed，却要继续依赖口播内容蒸馏。
- 云端视觉上传范围尚未展示并获得明确许可。
- 工作台运行目录、上游文件或来源 ID 与当前材料不一致。
- Cangjie 的质量门、覆盖审计、编译校验或真实压力测试失败。
- 即将登录、安装/覆盖现有 Skill、发布、删除或修改工作台，而用户未授权该具体动作。

## 支持矩阵与证据标准

来源工具边界、各来源的实验状态与文字完整性规则见 [source-routing.md](references/source-routing.md)。工作台启动、续跑、查看产物与排障见 [workbench-guide.md](references/workbench-guide.md)。两份参考按当前任务需要读取，不要在无关请求中全部加载。