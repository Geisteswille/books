# Books 个人书库

按学科整理的个人电子书库（中 / 英 / 阿三语），所有 `.pdf` 文件均通过 [Git LFS](https://git-lfs.com/) 管理。

## 使用说明

克隆本仓库前请确保已安装并启用 Git LFS：

```bash
git lfs install
git clone https://github.com/Geisteswille/books.git
```

如果本地只拉取到了指针文件，可按需拉取完整 PDF：

```bash
# 拉取全部 PDF
git lfs pull

# 仅拉取某一分类（节省流量与磁盘空间）
git lfs pull --include="01-语言学与NLP/**"
```

---

## 目录索引

### 01 语言学与 NLP

| 书名 | 作者 / 编者 | 年份 / 版次 | 语言 | 卷册 / 大小 |
| --- | --- | --- | --- | --- |
| [Corpus-Assisted Discourse Studies](01-语言学与NLP/Corpus-Assisted%20Discourse%20Studies%20-%20Gillings%20et%20al.%20%282023%29.pdf) | Mathew Gillings, Gerlinde Mautner, Paul Baker | 2023 | 英文 | 1 册 (2.3 MB) |
| [Discourse Analysis: A Practical Introduction](01-语言学与NLP/Discourse%20Analysis%20A%20Practical%20Introduction%20-%20Canning%20&%20Walker%20%282024%29.pdf) | Patricia Canning, Brian Walker | 2024 | 英文 | 1 册 (22 MB) |
| [Linguistic Fundamentals for Natural Language Processing](01-语言学与NLP/Linguistic%20Fundamentals%20for%20Natural%20Language%20Processing/) | Emily M. Bender, Alex Lascarides | I & II | 英文 | 2 册 (3.3 MB) |
| [Speech and Language Processing](01-语言学与NLP/Speech%20and%20Language%20Processing%20-%20Jurafsky%20&%20Martin.pdf) | Daniel Jurafsky, James H. Martin | — | 英文 | 1 册 (26 MB) |
| [Syntax: A Generative Introduction](01-语言学与NLP/Syntax%20A%20Generative%20Introduction%20%283rd%20ed%29%20-%20Andrew%20Carnie.pdf) | Andrew Carnie | 第 3 版 | 英文 | 1 册 (2.3 MB) |
| [The Study of Language](01-语言学与NLP/The%20Study%20of%20Language%20-%20George%20Yule.pdf) | George Yule | — | 英文 | 1 册 (100 MB) |
| [语料库应用教程](01-语言学与NLP/语料库应用教程.pdf) | — | — | 中文 | 1 册 (48 MB) |

### 02 翻译与 AI

| 书名 | 作者 / 编者 | 年份 / 版次 | 语言 | 卷册 / 大小 |
| --- | --- | --- | --- | --- |
| [Human-Centred AI in the Translation Industry](02-翻译与AI/Human-Centred%20AI%20in%20the%20Translation%20Industry.pdf) | — | — | 英文 | 1 册 (2.5 MB) |

### 03 中医药与阿拉伯医学

| 书名 | 作者 / 编者 | 语言 | 卷册 / 大小 |
| --- | --- | --- | --- |
| [汉阿英对照中医药学名词](03-中医药与阿拉伯医学/汉阿英对照中医药学名词/) | — | 中 / 阿 / 英 | 3 册 (419 MB) |
| [القانون في الطب（《医典》）](03-中医药与阿拉伯医学/القانون%20في%20الطب/) | ابن سينا (Ibn Sina) | 阿拉伯语 | 3 卷 (817 MB) |
| [الجامع لمفردات الأدوية والأغذية](03-中医药与阿拉伯医学/الجامع%20لمفردات%20الأدوية%20والأغذية%20لابن%20البيطار/) | ابن البيطار (Ibn al-Baytar) | 阿拉伯语 | 4 卷 (62 MB) |
| [التداوي بالأعشاب](03-中医药与阿拉伯医学/التداوي%20بالأعشاب.pdf) | — | 阿拉伯语 | 1 册 (11 MB) |

### 04 语言学习与教材

| 书名 | 作者 / 编者 | 语言 | 卷册 / 大小 |
| --- | --- | --- | --- |
| [DK英语10000词](04-语言学习与教材/DK英语10000词/) | DK | 中 / 英 | 5 册 (478 MB) |
| [العربية بين يديك（《你身边的阿拉伯语》）](04-语言学习与教材/العربية%20بين%20يديك/) | العربية للجميع | 阿拉伯语 | 8 册 (961 MB) |

---

## 命名与存放规范

- **目录层级**：按学科分一级目录；单册书直接放在分类目录下，多卷/分册书在分类下建独立子目录。
- **单册命名**：英文书采用 `书名 - 作者 (年份/版次).pdf`，中/阿文书保留原书名，去除来源站水印后缀。
- **多卷命名**：统一编号格式（如 `Vol 1`、`part1`、`p001-185`、`ج 1`），确保文件按顺序排列。
