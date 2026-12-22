# 倪海厦 · 原书证据层（nhx-evidence-kb）

把「倪海厦讲的东西」和「他自己写的原书页码」对上的**证据层**：术语 → 原书出处（PDF 页码 + 原文片段），外加 2986 张原版讲义的手写板书 OCR 索引。

> 在线直接查（不用下载）：https://funni.fun/kb/search.html?kb=evidence
> 板书浏览器：https://funni.fun/kb/board.html

---

## 这个仓库里有什么

| 文件 | 内容 | 规模 |
|---|---|---|
| `term-index/*.json` | **术语 → 引用**：每个词条列出它在哪本原书、哪一页、原文怎么说的 | 7 个模块，17576 个词条 |
| `pdf/manifest.json` | **18 部原版教材 PDF** 的页数/文字层标记/SHA256 | 3178 页 |
| `evidence-cards-parts/part-*.jsonl` | **10560 张原书证据卡**（分 7 片，4MB/片）：每张 = 原书页码 + 原文片段 + 术语标签 | 27.6 MB |
| `screenshot_ocr.jsonl` | **2986 张板书截图**的机器识别文字（每行一张图） | 2.0 MB |
| `board_manifest.json` | 板书清单：路径 + 所属科目 + 识别文字（截断 400 字） | 2986 条 |
| `toolchain/` | 证据层**工具链与质检基线**（2026-12-23 补采）：证据卡构建脚本、检索脚本、OCR 脚本、KG 检索/重排代码、**评测集与裁决规则**（answer_eval / pair_judge / rubric） | 37 个文件 |

`term-index` 的模块：`acupuncture`（针灸）、`bencao`（神农本草经）、`huangdi`（黄帝内经）、`shanghan`（伤寒论）、`jingui`（金匮要略）、`zhongjing-xinfa`（难经·四圣心源）。

### 原书证据卡覆盖的 24 部书

**倪海厦原版教材（8 部）**：人纪系列之针灸教程 / 神农本草经 / 伤寒论 / 金匮要略 /
仲景心法传讲同步文稿、2024新版人纪01针灸 / 02内经 / 03本草 / 04伤寒 / 05金匮同步文稿、
黄帝内经原文和翻译

**古籍原书（13 部，此前未入库）**：《针灸大成》569页 / 《黄帝外经》 / 《四圣心源》 /
《石室秘录》 / 《血证论》 / 《徐灵胎医书全集》 / 《医宗金鉴·金匮要略直书》 /
《医宗金鉴·伤寒论三阴病篇》 / 《医学衷中参西录》 / 《世补斋医书全集》 /
《证因方论集要》 / 《经穴深部构造的危险深度研究》×2

### toolchain/ 是什么

不是语料，是**证据层的方法论与质检基线**，学怎么「查得准」比查得多更重要：

| 目录 | 内容 |
|---|---|
| `toolchain/nihaisha_kg/` | 证据层 KG 检索实现：混合召回（向量 + 关键词）、重排、归一化、诊断 |
| `toolchain/scripts/` | 构建脚本：`build_pdf_evidence.py`（做证据卡）、`ocr_pdf_text.py`、`search_pdf_evidence.py`、`search_screenshots.py` |
| `toolchain/evals/` | **评测集与裁决规则**：问题-答案对、评分 rubric、judge 脚本、schema |
| `toolchain/docs/` | 证据层说明文档（含风险提示） |

🔴 想自己搭一套「术语 → 原书页码」的检索，照着 `scripts/` 改最省事。
🔴 想评估检索质量，用 `evals/` 里的 rubric，不要凭感觉。

### 怎么用证据卡

```python
import json
for line in open('evidence-cards.jsonl', encoding='utf-8'):
    c = json.loads(line)
    if '半夏' in (c.get('terms') or []):
        print(c['source_name'], 'p%s' % c['page'])
        print(c['text'][:300])
```

---

## 怎么用

### 1. 在线查（推荐，零安装）

```
https://funni.fun/kb/search.html?kb=evidence&q=半夏
https://funni.fun/kb/search.html?kb=evidence&q=桂枝汤
```

每条结果都带**原书页码**，例如：

```
神农本草经 · 半夏是水饮
  【倪海厦人纪系列之伤寒论.pdf p16】125053a536e3-p0016
  …汉制的八两约等于现在的六钱,所以汉制桂枝汤方桂枝三两去皮芍药三两甘草二两炙生姜二两…
```

### 2. 板书原图

板书图片（2986 张 webp）不放在这个仓库（体积 78MB），改走在线：

```
https://funni.fun/kb/board/bencao/0001.webp
```

浏览器页面：https://funni.fun/kb/board.html （按科目浏览 + 关键词搜 + 点开看大图）

### 3. 本地检索

```python
import json, glob, re

# 查某个术语在哪些原书、哪一页
for f in glob.glob('term-index/*.json'):
    d = json.load(open(f, encoding='utf-8'))
    for term, info in d.items():
        if term == '半夏':
            for c in info.get('citations', []):
                print(c.get('source_name'), 'p%s' % c.get('page'))
                print(c.get('snippet', '')[:200])
```

---

## 数据来源与权利边界

- **来源**：[JuneYaooo/nihaisha-nishi-tcm](https://github.com/JuneYaooo/nihaisha-nishi-tcm)（第三方整理的倪海厦原版教材证据层）。板书截图 2986 张来自该仓库的 `assets/screenshots/`。
- **板书 OCR 文字是机器识别的**（rapidocr），手写体识别率有限，**只用于定位到哪张图**，不能当定字依据。
- 原版讲义、字幕的著作权属于原作者与相关权利人。本仓库只作学习检索用途，不主张原讲义著作权。
- 引用片段均标注原书出处（书名 + 页码 + 卡片 ID），可回查。

---

## 姊妹仓库

| 仓库 | 内容 |
|---|---|
| [funni-fun165/tianji-kb](https://github.com/funni-fun165/tianji-kb) | 《天纪》508 篇 · 约 390 万字 |
| [funni-fun165/tcm-kb](https://github.com/funni-fun165/tcm-kb) | 《人纪》中医 581 篇 · 2260 万字 |
| [funni-fun165/preqin-kb](https://github.com/funni-fun165/preqin-kb) | 先秦道家原典 |
| [funni-fun165/funni-fun](https://github.com/funni-fun165/funni-fun) | 古零／元吾氏 |

---

## 姊妹站

- 全文检索：https://funni.fun/kb/search.html
- 接自己的 AI：https://funni.fun/kb/connect
