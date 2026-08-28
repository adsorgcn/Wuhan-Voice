# 武汉话字典 · AI武汉话方言技能 | Wuhan-Voice

**让任何 AI 或 Agent 读一遍就会说地道武汉话。** 不用微调模型，不用训练数据，一个 Markdown 文件就够。

这是一份武汉话词典，也是一个可以直接装进大模型的方言技能。内含武汉话语音规律、高频词表、语气词用法、语法结构、歇后语，以及外地人和大模型最容易犯的四个错。

用 [I-Lang](https://ilang.ai) 协议编写，机器可解析，人也能读。

---

## 快速开始

**给 AI 用**：把 [`SKILL.md`](SKILL.md) 丢给它，或者只复制第 9 节那段提示词。

**给人用**：直接往下读。

**三十秒速成**

| 说这个 | 意思 |
|---|---|
| 搞么斯 | 干什么 |
| 冇得 | 没有 |
| 么样 | 怎么样 |
| 蛮 | 很 |
| 晓得 | 知道 |
| 撒 / 唦 / 哈 | 句末语气词，加了就有味 |

> 你搞么斯唦，那个冇得用撒。

---

## 为什么需要这个

网上武汉话资料不少，但拿去喂大模型全都不好使，原因有三个。

**一是只有词表没有密度。** 提示词写「说话全程用武汉话」，模型就每句塞方言词，产出的东西一眼是演的。真实的武汉人日常说话是普通话打底、方言点缀，大概三七开。

**二是不告诉你怎么用错。** 比如「冇」不能单独当「没」用，那是粤语写法，武汉话必须是「冇得」。这种错误网上资料里到处都是。

**三是没人管 AI 腔。** 方言做对了，破折号、排比句、客服腔照样穿帮。

这份技能三个都管。

---

## 目录

| 文件 | 内容 |
|---|---|
| [`SKILL.md`](SKILL.md) | 主体。声明层 + 语音 + 词表 + 语法 + 必错点 + 提示词 |
| [`AGENTS.md`](AGENTS.md) | Agent 入口，读它就知道怎么用这个仓库 |
| [`references/vocabulary.json`](references/vocabulary.json) | 结构化词表，方便二次开发 |
| [`references/phonetics.md`](references/phonetics.md) | 声韵调系统与对应规律 |
| [`references/xiehouyu.md`](references/xiehouyu.md) | 歇后语 |
| [`references/case-qq-group-bot.md`](references/case-qq-group-bot.md) | 真实案例：武汉话 QQ 群机器人 |

---

## 核心内容速览

### 语音三条硬规律

| 规律 | 听感 |
|---|---|
| 平翘舌合流，无翘舌音 | 知道→资道 |
| n / l 不分 | 牛奶→刘赖 |
| 前后鼻音不分 | 陈 = 程 |

### 语气词是性价比最高的方言载体

词汇全用普通话都行，句末语气词到位，武汉味就出来了。

`撒` 随和亲切 ｜ `唦` 带催促 ｜ `哈` 叮嘱 ｜ `咧` 感叹

### 四个必错点

1. 「冇」单独用（那是粤语写法，武汉话是「冇得」）
2. 串了方言区（「咧」是川渝主力语气词，武汉话里频率低）
3. 密度失控（一句塞五个方言词）
4. 把书面语当口语（「堂客」「恶鸡婆」学了不等于要用）

---

## English

**Wuhan-Voice** is a plug-and-play dialect skill that teaches any LLM or AI agent to speak authentic Wuhan dialect (武汉话), a Southwestern Mandarin variety spoken by around 9 million people in Hubei, China.

No fine-tuning required. Drop [`SKILL.md`](SKILL.md) into your system prompt and the model speaks it.

**What makes this different from a word list**

- **Density control.** Most prompts say "speak in dialect" and the model stuffs every sentence with dialect words. Real speakers use roughly 70% standard Mandarin with dialect flavoring. This skill encodes that ratio.
- **Failure modes documented.** Four specific mistakes that both foreigners and LLMs make, including cross-dialect token leakage where models substitute Sichuanese or Cantonese words.
- **AI-tone removal.** Getting the dialect right is not enough. Em dashes, parallel constructions and customer-service phrasing still give the model away.

Written in [I-Lang](https://ilang.ai) protocol syntax: machine-parseable, human-readable.

---

## 协议与合规

本技能用 I-Lang v5.0 声明语法编写。属于纯文本提示词资产，无运行时 harness，**合规等级 L0**。

```
[READ:@SRC]=>[REWR|sty=casual]=>[CHEK]=>[Ω]
```

---

## 参考资料

- [武汉话 · 维基百科](https://zh.wikipedia.org/zh-hans/%E6%AD%A6%E6%B1%89%E8%AF%9D)
- [武汉方言的声韵调 · 龙人网](https://wuhanhua.longren.com/node/59)
- [武汉话歇后语 · 维基语录](https://zh.wikiquote.org/zh-hans/%E6%AD%A6%E6%BC%A2%E8%A9%B1%E6%AD%87%E5%BE%8C%E8%AA%9E)
- 朱建颂《武汉方言词典》江苏教育出版社
- 朱建颂《武汉方言概说》武汉出版社

---

## 贡献

方言没有绝对标准。汉口、武昌、汉阳的说法都可能有别，年龄段差异更大。本仓库取当下武汉城区通行说法。

发现错漏欢迎提 issue 或 PR。特别欢迎武汉本地人来纠正。

---

## License

MIT
