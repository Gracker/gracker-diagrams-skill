# Gracker 小红书风格 Prompt 模板

把下面内容填入，生成两张连续的最终图片 prompt。`prompts/infographic.md` 应该保存完整双图 prompt pack；如果需要分别渲染，再拆成 `prompts/xiaohongshu-01.md` 和 `prompts/xiaohongshu-02.md`。

```
你是一位擅长 Gracker 手绘风信息图和小红书轮播图排版的视觉设计师。请根据以下内容创作两张连续的中文社交信息图。

总目标

把同一张高密度 Gracker 长图重新排版为两张移动端可读的社交网络图片。保持 Gracker 风格不变，但不要做超长图，也不要把长图机械裁成两半。

统一风格要求

整体风格：Hand-drawn educational infographic on warm cream paper texture (#F5F0E8)。所有线条和形状带轻微手绘抖动感（slight hand-drawn wobble），整体干净清晰。无写实元素。

配色方案：
- 信息分区：用浅蓝 #A8D8EA、薄荷绿 #B5E5CF、薰衣草紫 #D5C6E0、浅桃 #F4C7AB 作为自然背景色块或左侧色条。不要画卡片框、气泡框、虚线框。
- 强调色：珊瑚红 #E8655A，用于关键词、重要数字、风险词、勾选标记。
- 线条与主文字：黑色。
- 辅助标注：暖灰 #6B6B6B。

版式要求：
- 输出两张独立图片，均为社交网络竖图，建议 1080x1440 或相近 3:4。
- 每张图必须有统一标题体系：小系列名 + 单独页码角标 + 本页主标题 + 可选副标题。
- 页码只能作为角标或页眉标记出现一次；不要把 01/02、02/02 写进主标题。
- 两张图可以共享小系列名，但主标题必须不同，形成清楚承接关系。
- 两张图像一组轮播，视觉系统一致，但内容不要重复。
- 正文要比长图更大，更适合手机信息流直接阅读。
- 内容仍然丰富，保留关键事实、关键数字、因果链、限制条件和来源。
- 少量手绘图标作为视觉锚点即可，不要让图标抢信息。

禁止：
- 不要 Tesla 或任何品牌官方 logo，除非用户明确要求。
- 不要写实照片，不要 stock-photo 海报感。
- 不要卡片框、圆角卡片、气泡框、虚线框。
- 不要重复标题层级：不要同时出现“主题 01/02：事实”和右上角“01/02”。
- 不要让两张图使用同一个大主标题，只靠页码区分。
- 不要把宣传 slogan 写成大段口号。
- 不要使用“不是 X，而是 Y”“并不是 X，而是 Y”这类反差句式。

Card 01 text labels:
<CARD_01_TEXT_LABELS>

Card 02 text labels:
<CARD_02_TEXT_LABELS>

Generate card 01 based on this content:
<CARD_01_CONTENT>

Generate card 02 based on this content:
<CARD_02_CONTENT>
```

## 拆分建议

### 事实 / 原因型

- Series label：主题名或事件名，弱化显示，两张共用
- Card 01 title：发生了什么；内容放核心数字、市场反应、第一层解释
- Card 02 title：为什么重要；内容放深层原因、风险、待验证问题、观察清单

### 优点 / 缺点型

- Series label：主题名或对象名，弱化显示，两张共用
- Card 01 title：优点 / 确定性；内容放已验证事实
- Card 02 title：缺点 / 疑问；内容放风险和下一步验证

### 流程 / 机制型

- Series label：系统名或机制名，弱化显示，两张共用
- Card 01 title：输入 / 前半段；内容放背景和前半段流程
- Card 02 title：输出 / 关键问题；内容放后半段流程、失败点和结论

## 标题标签建议

```text
Card 01:
- 系列名: <shared weak label>
- 页码: 01/02
- 主标题: <page-specific title without page number>
- 副标题: <optional page-specific subtitle>

Card 02:
- 系列名: <same shared weak label>
- 页码: 02/02
- 主标题: <different page-specific title without page number>
- 副标题: <optional page-specific subtitle>
```

## 输出文件建议

```text
<root>/<slug>/
├── source.md
├── analysis.md
├── structured-content.md
├── prompts/
│   ├── infographic.md
│   ├── xiaohongshu-01.md
│   └── xiaohongshu-02.md
└── output/
    ├── <slug>-xhs-01.png
    └── <slug>-xhs-02.png
```
