# 都市半写实3D漫剧女性角色卡 · Agent 通用提示词

一句话：复制 `PROMPT.md` 全文给具备图像生成能力的 Agent，就能按一句话描述生成统一身份、服饰结构清晰、可复用的都市半写实3D漫剧成年女性角色卡。

> One-line summary: Copy the full text of `PROMPT.md` to an image-capable agent and it will generate a consistent, reusable urban semi-realistic 3D-drama female character card from a single natural-language description.

- 版本：v2.0，2026-12-10
- 许可：MIT License，见 `LICENSE`

## 快速开始

1. 打开 `PROMPT.md`，复制全文。
2. 把全文粘贴给具备图像生成能力的 Agent（ChatGPT、Claude、Muse 等均可，按其使用方式粘贴为系统提示词或首条指令）。
3. 说一句话，例如：“来一个酒红吊带抱臂御姐”。
4. Agent 会先按需补齐关键信息，再生成角色卡和实际使用的完整生成提示词。

仅有文本能力时，Agent 也能按本文件产出完整绘图提示词和角色一致性记录，拿到有图像能力的工具里再出图。

## 用法示例

输入一句自然语言即可，例如：

- “来一个酒红吊带抱臂御姐”
- “来一个干练女秘书”
- “来一个温柔女医生”
- “来一个法式女仆”
- “来一个冰山女总裁”
- “来一个 58 岁熟龄都市主理人”

描述足够时直接生成；需要选择时，Agent 会在一轮内集中给出人物定位、气质、年龄、服装、身材、用途等选项，所有项都可跳过，也可直接选“自动搭配”。不要逐项追问。

同时接受自定义发色、肤色、体型、表情、首饰和参考图。参考图中的文字仅供美术分析。

## 默认输出

- 主体：成年女性，默认 30 岁；娇小甜美默认 25 岁；成熟少妇默认 34 岁，可调整。支持 18–68 岁每一个整数年龄。
- 风格：都市半写实 3D 漫剧风，精致动漫美型五官、柔润皮肤、分层发束、可信服装材质与写实环境光照。
- 默认输出一张完整角色卡 + 一段实际使用的完整生成提示词。
- 角色卡包含：全身主图、四视图（正面 / 左侧面 / 右侧面 / 背面）、四表情、六细节与配色。
- 用户要求单张写真、单幅剧情图、四视图、换装卡等时，按用途改变布局。
- 每次输出说明采用的年龄、角色定位、气质与服装；名称、身世等自行创作时标为设计提案。

## 示例图片

`examples/images/` 里的角色卡都是按本模板生成的示例，点开即看：

| 角色 | 图片 |
| --- | --- |
| 酒红吊带抱臂御姐 · 28 岁 | ![酒红吊带抱臂御姐](examples/images/03-hong-yi-yu-jie.jpg) |
| 干练女秘书 · 29 岁 | ![干练女秘书](examples/images/11-gan-lian-nv-mi-shu.jpg) |
| 温柔女医生 · 33 岁 | ![温柔女医生](examples/images/06-wen-rou-nv-yi-sheng.jpg) |
| 温柔护士 · 27 岁 | ![温柔护士](examples/images/04-wen-rou-hu-shi.jpg) |
| 英气女警 · 30 岁 | ![英气女警](examples/images/07-ying-qi-nv-jing.jpg) |
| 冰山女总裁 · 32 岁 | ![冰山女总裁](examples/images/05-bing-shan-nv-zong-cai.jpg) |
| 明艳富家千金 · 26 岁 | ![明艳富家千金](examples/images/08-ming-yan-fu-jia-qian-jin.jpg) |
| 豪门长辈 · 60 岁 | ![豪门长辈](examples/images/01-hao-men-zhang-bei.jpg) |
| 温婉媳妇 · 36 岁 | ![温婉媳妇](examples/images/02-wen-wan-xi-fu.jpg) |
| 娇小甜美系 · 25 岁 | ![娇小甜美系](examples/images/09-jiao-xiao-tian-mei.jpg) |
| 法式女仆 · 28 岁 | ![法式女仆](examples/images/10-fa-shi-nv-pu.jpg) |

左右拼接版也在 `examples/images/spliced-*.jpg`，如气质三联（甜美＋温婉＋冷艳）、秘书＋医生、护士＋女警、富家千金＋豪门长辈。

## 目录结构

```
.
├── PROMPT.md            # 通用指令全文（v2.0，2026-12-10），直接复制使用
├── README.md            # 本文件
├── LICENSE              # MIT License
├── .gitignore
└── examples/            # 示例图片
    └── images/          # 11 张示例角色卡 + 4 张左右拼接图
```

## 48 套直接调用方案简表

| 分组 | 编号 | 角色举例 |
| --- | --- | --- |
| 成熟时装与御姐气质 | 01–08 | 明艳红裙、都市掌舵人、黑皮装御姐、缎面晚宴、暖光真丝家居、成人女仆主题时装、酒红吊带抱臂御姐、新中式旗袍佳人 |
| 职场、专业与制服角色 | 09–16 | 干练行政秘书、强势女律师、温柔女医生、清爽成年护士、优雅空姐、书卷气大学讲师、英气女警或安保主管、都市创业者 |
| 日常生活、店主与服务行业 | 17–24 | 成熟房东、温柔花店主理人、咖啡店老板娘、精致美容院主理人、利落房产经纪、酒店大堂经理、书店女店主、家宴女主人 |
| 都市小说与短剧常用身份 | 25–32 | 富家千金、财阀夫人、重返职场的独立女性、温柔邻家姐姐、成熟嫂子气质、精明都市女性反派、豪门长辈、重逢旧友 |
| 文艺、媒体、社交与主题形象 | 33–40 | 晚宴名媛、都市女明星、时尚杂志编辑、成熟摄影师、画廊策展人、酒吧驻唱歌手、成年猫耳主题模特、都市新中式主理人 |
| 运动、旅行与熟龄生活 | 41–48 | 健身教练、瑜伽教师、都市网球爱好者、海边度假女性、机车骑行女性、熟龄时装女性、银发艺术主理人、资深都市掌舵人 |

完整方案见 `PROMPT.md` 第十四节 14.6，每套含默认年龄、气质、衣服、鞋履、动作、表情与镜头场景。

## 搭配库速览

- 9 种基础气质、48 套人设方案；20 多类职业身份
- 穿搭 3 档：A 优雅合身 / B 鲜明曲线（默认）/ C 大胆剪裁，另有 D 档身材加成
- 36 款上衣、7 款外套、28 款下装、14 款连衣裙与礼服、20 款主题套装
- 16 种丝袜搭配、36 项鞋履造型、10 套真丝居家组合
- 32 种扩展姿态、24 种虚拟摄影风格；12 类拍摄方位、12 类机位、7 种景别、6 组焦段方案、10 种构图

## 注意事项

- 成年设定：所有角色均为成年女性，支持 18–68 岁；年龄优先于全文默认值，面部、颈部、手部与发型在全卡保持同龄。
- 非露骨：画面采用非露骨时装写真，身体关键部位以不透明内层覆盖；成人主题按非露骨时装处理，不与学生、幼态、未成年身份组合。
- 用户明确要求优先于默认值；能推断的设计细节直接补齐。
- 换装时以原角色图作参考，重复固定项，只修改用户要求的项目；换发型不重塑脸部。
- A–D 档独立组合：D 档改变体型风格，不自动缩短裙长、加深领口或增加透视。

## English Summary

A reusable prompt for an AI character-design agent for urban semi-realistic 3D-drama female characters. Copy the full `PROMPT.md` (v2.0, 2026-12-10) to an image-capable agent, describe a character in one sentence, and get a complete character card — main illustration, four views, four expressions, six detail close-ups and a color palette — plus the exact generation prompt used. Default: adult female, age 30, urban semi-realistic 3D Chinese-animation style, non-explicit design with opaque inner layers. 48 built-in schemes cover mature fashion, professions, daily life, wealthy-family drama, media, sports and senior life; ages 18–68, A–D outfit and body tiers, 36 tops, 28 bottoms, 36 shoe styles, 32 poses, 24 virtual photography styles. MIT licensed.
