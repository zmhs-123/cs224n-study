# Stanford CS224N Study Notes & Assignments

整理自 Stanford **CS224N（Natural Language Processing with Deep Learning）** 课程学习过程，包含美化排版后的 Markdown 课程笔记、原始手写笔记/作业 PDF 归档（已压缩适配 GitHub 大小限制）以及 **A1 → A2 → A3** 完整作业作答与代码实现。

---

## 完成概览

| 模块 | 主题 | 状态 | 关键结果 / 说明 |
|---|---|---|---|
| **课程笔记** | L1–L4、L7–L9 | ✅ 已整理 | [Markdown 美化版](notes/CS224N-课程笔记.md) · [手写 PDF](notes/pdfs/cs224n-notes.pdf) |
| **A1** | 词向量与 GloVe 探索（Spring 2024） | ✅ 已完成 | 含共现矩阵、SVD 降维、近义/反义、类比与偏差分析（24 个代码格已运行） |
| **A2** | Word2Vec 推导与神经依存句法分析（Winter 2026） | ✅ 已完成 | 单测全部通过；Full 模型 **Dev UAS = 88.42 / Test UAS = 88.83**（参考 > 87） |
| **A3** | 自注意力与 Decoder-only Transformer（Winter 2026） | ✅ 已完成 | `pytest` **6/6 passed**；100 步训练 loss 由 `10.824` 平稳降至 `10.747` |

---

## 仓库目录结构

```text
.
├── notes/
│   ├── CS224N-课程笔记.md                 # L1-L4, L7-L9 结构化 Markdown 笔记（含 LaTeX 公式与对比表）
│   └── pdfs/
│       ├── cs224n-notes.pdf               # 原始手写笔记扫描归档（22 页有效内容，压缩版）
│       └── cs224n-homework.pdf            # 原始手写作业扫描归档（A2 & A3 推导，6 页）
├── CS224N-Study/
│   ├── 00-从这里开始.md                    # 完整分步学习与环境配置操作手册
│   ├── A1-Word-Vectors/
│   │   ├── 00-中文导学.md
│   │   └── student/exploring_word_vectors.ipynb
│   ├── A2-Word2Vec-Dependency-Parsing/
│   │   ├── 00-中文导学.md
│   │   ├── 01-我的作答.md                  # A2 Q1–Q3 完整数学推导、转移表与实测 UAS
│   │   ├── assignment2-winter2026.pdf
│   │   └── official-starter/a2/           # parser_transitions.py / parser_model.py / run.py
│   └── A3-Transformer/
│       ├── 00-中文导学.md
│       ├── 01-我的作答.md                  # A3 Q1–Q3 完整推导、单测与训练曲线分析
│       ├── assignment3-winter2026.pdf
│       └── cs224n-A3-student/             # model_solution.py / train.py / losses_and_grad_norms.png
├── .gitignore
└── README.md
```

---

## 快速导航

- **课程笔记（推荐先看）**：[notes/CS224N-课程笔记.md](notes/CS224N-课程笔记.md)
  - 覆盖 L1（Word2Vec）、L2（负采样 / SVD / GloVe / NER）、L3（Jacobian / 反向传播）、L4（依存句法 / Arc-Standard）、L7（Seq2Seq Attention）、L8（Self-Attention / 位置编码 / 多头注意力 / Transformer）、L9（BPE / BERT / T5 / GPT 预训练）。
- **A1 词向量 Notebook**：[exploring_word_vectors.ipynb](CS224N-Study/A1-Word-Vectors/student/exploring_word_vectors.ipynb)
- **A2 书面作答 & 实测指标**：[A2/01-我的作答.md](CS224N-Study/A2-Word2Vec-Dependency-Parsing/01-我的作答.md)
- **A3 书面作答 & 训练曲线**：[A3/01-我的作答.md](CS224N-Study/A3-Transformer/01-我的作答.md)

### A3 100 步训练曲线

![A3 100-step Training Loss and Gradient Norm](CS224N-Study/A3-Transformer/cs224n-A3-student/losses_and_grad_norms.png)

---

## 环境与复现说明

为保持仓库轻量、避免超出 GitHub 单文件限制，以下大型数据与权重文件已在 `.gitignore` 中排除：

- A2 数据集：`en-cw.txt`、`train.conll`、`train.gold.conll` 及训练权重 `results/`
- A3 缓存数据集：`datasets/tinystories_10pct_chunk_size_512.pt`
- 原始备份压缩包：`*.zip`

如需完整复现训练，可从 Stanford CS224N 官方课程页获取原始 starter 数据包并放入对应目录：

- [Stanford CS224N Spring 2024（A1）](https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1246/index.html#schedule)
- [Stanford CS224N Winter 2026（A2 / A3）](https://web.stanford.edu/class/cs224n/#schedule)

### 快速验证命令

```powershell
# A2 转移逻辑与模型结构检查
cd CS224N-Study/A2-Word2Vec-Dependency-Parsing/official-starter/a2
python parser_transitions.py part_c
python parser_transitions.py part_d
python parser_model.py -e
python parser_model.py -f

# A3 Transformer 单元测试
cd CS224N-Study/A3-Transformer/cs224n-A3-student/tests
python -m pytest test_student.py -q
```
