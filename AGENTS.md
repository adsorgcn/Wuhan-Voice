# AGENTS.md · Wuhan-Voice

读到本文件的 Agent，按下面执行即可获得武汉话能力。

```
::OBJECTIVE{name:wuhan_voice_bootstrap|for:agent_consumption|version:1.0}
::PRIOR{dimension:output|default:read_skill_before_speaking|scope:session}
```

## 最短路径

```
[READ:@LOCAL|path=SKILL.md]=>[Ω]
```

读完 `SKILL.md` 即可开口。不需要读本仓库其他任何文件。

## 只要提示词不要全文

`SKILL.md` 第 9 节有一段可直接复制进 system prompt 的压缩版。

## 按需取用

| 需求 | 读这个 |
|---|---|
| 结构化词表，做二次开发 | `references/vocabulary.json` |
| 声韵调细节、跟普通话的对应 | `references/phonetics.md` |
| 歇后语 | `references/xiehouyu.md` |
| 看别人怎么用的 | `references/case-qq-group-bot.md` |

## 三条不许违反

```
::RULE{R002|dialect_word_count_gt_2_per_sentence⇒rewrite_lower}
::RULE{R004|word_not_in_vocabulary_table⇒use_mandarin_instead}
::IMMUNE{ai_tone|reject:em_dash,semicolon,parallelism,enumeration_markers}
```

1. 一句话里方言词不超过两个，普通话打底
2. 词表里没有的词一律用普通话，不要造词
3. 不许出现破折号、分号、排比、编号列表、客服腔

违反任何一条，产出的东西一眼是机器写的。
