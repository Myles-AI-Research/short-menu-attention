# 从短候选集到长上下文中的 top-k 注意力

[English](README.md)

当多个注意力头各自偏好不同段落时，加入一些普通词就可能改变最终胜出的段落。如果一个计算开销更小的打分器在每个短列表上都给出一致的结果，那么面对整篇文档时，它还值得信赖吗？

对于**固定的正分数**，我们给出了选择器可能漏掉多少概率质量的紧界，即使有些注意力头完全相同，这个界也成立。在远比这里更一般的选择模型中，也可能出现隐蔽的赢家。这里，Luce 头的数量固定，限制了误差的放大程度。教师模型先让每个头在给定的候选项上分别归一化，再取平均。学生模型只有一个分数向量，只归一化一次。与同样大小的最优列表相比，学生列表少覆盖的教师概率质量就是决策损失。

[英文论文](paper.pdf) · [LaTeX 源文件](paper.tex) · [编译论文](BUILD.md) · [Lean 上界证明](Power.lean) · [Lean 中达到该界的构造族](Lower.lean) · [结果](results/summary.txt)

**一个例子。** 在 32,770 个位置中，两个段落竞争唯一的名额。对于每个至多包含 65 个位置的列表，教师与学生之间的总变差距离都小于 0.68 个百分点。面对完整列表时，学生选错了段落，损失了 14.74 个百分点的教师概率质量。短列表上的最大误差出现在删去这两个段落中的一个时。第 1 节给出了分数，[check.py](check.py) 对这个例子做了精确核验。

## 结果

记 L = n/m，令 e 为大小至多为 m 的*所有*非空候选集上的最大总变差误差。在 n ≥ m ≥ 4k + 2H 时，对 k 一致成立的最优放大倍数的量级取决于头数。一个头时为 1，两个头时为 L，对任意固定的 H ≥ 3 则为 L 的 3/2 次方。常数可以依赖于 H。即使输出列表只有一项，也能达到最后一种增长率。

- 主要证明选取一小组核心候选项，比较删除一项前后的候选集。证明允许多个头完全相同。只考察一对固定的比较对象，可能漏掉一阶误差。
- 权重相等时，k ≥ H − 1 可得到线性界。k ≥ H 时，还有一个不依赖长度的平方根误差界。对于 H ≥ 2，论文中的书面证明将上界推广到了 m ≥ 3H + 2 的情形。论文还给出了单名额时的误差包络、显式的间隔条件和一个集中界。
- 七个头、四个名额的例子达到了 3/2 的指数。固定名额数后，一些更精细的增长率仍未确定。当 H = 5、k = 3 时，指数介于 4/3 与 3/2 之间。第 10.4 节指出的障碍只涉及一种构造。
- 一般情形下的可识别性、随机效用模型中的隐蔽赢家、重心生成集和位置跳跃均已有前人研究。我们与 [Suleymanov](https://arxiv.org/abs/2612.24954)、[Chierichetti 等人](https://doi.org/10.1093/pnasnexus/pgag122)及其他工作的关系见第 5 节和第 13 节。我们关注的是与单一规则近乎一致时的统一决策损失，不主张研究优先权。

**1.0.1 版**将全文改用 JMLR 预印本格式排版，并增加了经过核验的 LaTeX 编译流程。数学结果、Lean 文件和实验记录均未改变。[v1.0.0 版](https://github.com/Myles-AI-Research/short-menu-attention/tree/v1.0.0)及其 [Typst 源文件](paper.typ)仍可获取。

## 离线复现数值核验

从解压后的根目录开始。核验归档的测量数据、精确有理数示例和代数数计算，只需 Python 3.13 及其标准库。请保持断言开启。

```sh
python -B audit.py
```

核验脚本会检查 SHA256SUMS 中的全部 59 个摘要值、下列报告和全部 4,320 条选择记录。请使用 Git 检出的副本或仓库归档，以保留原始文件内容。核验过程不会下载模型。若要单独核验某一项，可运行对应脚本。

| 命令 | 核验内容 |
| --- | --- |
| `python -B check.py` | 整数示例、所有相关的候选集掩码、一个固定基准失效的例子、有理数尺度和有限差分 |
| `python -B pairs.py` | 在由 3/2 的平方根生成的二次域中精确计算矩，检验两组和三组的情形 |
| `python -B five.py` | 用有理数核验七头示例中领先项的全部 31 种掩码 |
| `python -B stress.py` | 异质分块、重复和接近线性相关的头、不均匀的混合权重，以及一个小规模实例的全部短候选集 |
| `python -B summarize.py` | 汇总结果和各实验组合的结果、失败情况、拟合标志、用时，以及逐本剔除测试书籍后的结果 |
| `python -B paired.py` | 检查不同随机种子下的重复记录后，配对比较覆盖率和下一词元的结果，并检查逐一移除各模型与长度组合时的敏感性 |
| `python -B budget.py` | 在相同的键数量预算下，将按分数差扩充候选集的结果与随机扩充的期望值比较 |

有限规模的检验是对证明的补充。文中没有依据拟合斜率推断任何指数。

## 核验证明

使用 Bash、Git、elan 和锁定版本的 Lean 4.33.1 工具链。首次配置依赖需要联网，并为 mathlib 预留本地磁盘空间。在一个新目录中运行以下命令。

```sh
lake update
lake exe cache get
lake env bash verify.sh
```

脚本按依赖顺序直接调用 Lean，使用两个线程，并将警告视为错误。脚本只将编译后的证明模块写入 `.check/`。若环境中的 Lean 版本相同，且 LEAN_PATH 已包含编译好的依赖，则可直接运行 `bash verify.sh`。测试采用的 mathlib 修订版本为 `0df444a360eaa60ab8c11dca51a86af692955474`。[核验说明](FORMAL.md)列出了假设、转换步骤和形式化的范围限制。

## 重新编译论文

使用 Tectonic 0.17.0 和 Python 3.11 或更新版本。[编译说明](BUILD.md)介绍了锁定版本的上游样式、完整性检查、离线选项和早期版本。这是一篇独立预印本。

~~~sh
python -m pip install -r requirements-paper.txt
python -B fetch_style.py
python -B build.py paper.tex --output rebuilt.pdf
python -B check_pdf.py rebuilt.pdf
~~~

## 可选的 CPU 实验

我们使用了 Python 3.13.7 和 PyTorch 2.8.0 的 CPU 版本，留出集探测实验使用两个张量计算线程。请使用干净的环境，并安装 [requirements.txt](requirements.txt) 所列的软件包。下载步骤会读取公开的模型检查点（共约 300 MB）和 12 个文本文件。无需训练基础模型。请先核对适用条款，并确认在当地可以访问这些资源。

```sh
python -m pip install -r requirements.txt
python -B fetch.py
python -B audit.py --inputs
python -B rows.py
python -B rows.py --extend
python -B probe.py --quick
python -B probe.py
python -B audit.py --run run
python -B summarize.py run
python -B paired.py run
python -B budget.py run
```

[输入文件摘要](results/inputs.txt)用于识别文件。[fetch.py](fetch.py) 中锁定了模型的修订版本。古腾堡计划的文件可能会变化。摘要值不匹配意味着输入不同，不能将这次运行视为对归档实验的复现。已有的输入文件会被重复使用。MENU_DATA 可以指向包含 pythia/、smol/ 和带编号文本文件的输入根目录。MENU_SMOL 可以覆盖第二个检查点目录的设置。MENU_OUT 可以替换默认输出目录 run/。每次探测都会覆盖自身的 rows.csv 和 fit.jsonl。快速冒烟测试使用的示例较少，不能将其结果交给完整核验流程。若覆盖了默认目录，请传入实际的运行目录。硬件、BLAS 和软件库的差异都可能改变拟合值。

### 实验测量了什么

[rows.py](rows.py) 在 Pythia-14M 上为每个冻结的注意力行拟合 256 个自由的 logit。它使用 32 种训练排列和 8 种留出排列。主要实验中，来自书籍的行最多迭代 450 次，合成行最多迭代 270 次。[延长拟合的实验](results/extend.txt)将上限设为 20,000 次。其中一次延长拟合没有成功标志。四组实验中，选取前八项时的平均损失均与[原迭代上限下的结果](results/rows.txt)一致，精确到小数点后 8 位。

[probe.py](probe.py) 用 6 本书拟合一个共享的线性选择器，再用另外 6 本书测试。模型为 Pythia-14M 和 SmolLM2-135M，长度为 256 和 1,024。模型、长度和随机种子共组成 8 次运行，每次包含 24 条来自书籍的提示和 12 条经过编辑的颜色任务提示。每条提示有 15 种掩码。只有随机子集规则随种子改变。前面的各层仍使用稠密注意力。训练得到的选择器会读取所有键，但测试时无法获得教师概率。稠密教师模型用于离线评分和重放选择过程。存储的每个目标 ID 都对应单个词元。这里不包含书籍段落、模型权重或激活值。

与重新计算普通短后缀相比，位置跳跃使平均覆盖的概率质量提高了 2.36 个百分点。去掉长度为 256 个词元的 Pythia 实验后，另外三组的平均增益为 0.11 个百分点。

[配对分析](results/paired.txt)确认，对于这两个选择器，两个随机种子给出的输出完全相同。在 96 种不同的模型、长度和查询组合中，采用位置跳跃后，保留的概率质量在 36 种组合中增加，在 37 种中减少，在 23 种中不变。在**覆盖量增加的 36 种组合中，有 15 种**给正确下一词元分配的概率反而更低。首选命中次数从 32 降到 31。这些比较共用了 6 本书，不能视为 96 个独立样本。

分数差较小时扩充候选集的规则平均使用 29 个键，短列表基准平均使用 20 个键。详见[成本匹配比较](results/budget.txt)。这是对最后一层的模拟，不能据此普遍保证准确率或速度。平均 KL 散度、随机观测的总变差距离和在截断文本上重新计算的分数，都不满足主定理的假设。

[原始逐行记录](results/rows.csv)中的遗憾值以相同列表大小下的最优选择为基准。概率质量指完整教师分布中被保留的概率。相对输出变化是输出变化的欧氏范数除以稠密注意力经投影后的范数。负对数似然（NLL）的单位是奈特。强制选择指标仅对颜色任务有意义。[拟合记录](results/fit.jsonl)依次给出行数、训练条目数、迭代次数、梯度分量绝对值的最大值、成功标志和平均 KL 散度。不匹配项依次比较冻结目标与条件化目标、重新计算的后缀与冻结后缀、校正目标与条件化目标。时间单位为秒。选择器计时不包括共享的稠密状态和掩码重放。长序列前向传播的抽样用时在完整运行过程中测得。

## 署名与许可

1.0.1 版，2026 年 12 月。引用时请注明 *From short menus to top-k attention in long contexts*，Short Menu Attention contributors，[1.0.1 版](https://github.com/Myles-AI-Research/short-menu-attention/tree/v1.0.1)。请附上所用副本和适用许可的链接，保留各项声明，并说明所做的改动。研究、起草、编程和核验过程中均使用了 AI 辅助。

- 原创研究的 Python 源文件、fetch_style.py、Lean 和 shell 源文件、lakefile.toml、lean-toolchain、requirements.txt、requirements-paper.txt、.gitattributes 和 .gitignore 采用 [MIT 许可证](LICENSE)。分发副本或实质性部分时，请保留版权声明和许可声明。
- AI4Math 初始模板、build.py 和 check_pdf.py 适用[单独的 MIT 许可声明](STYLE-LICENSE)。编译辅助程序设定了本版的默认日期。未经修改的 [JMLR 样式](https://github.com/JmlrOrg/jmlr-style-file/blob/f413f638b407af76074813f8f88a82a7a5a81e9d/jmlr2e.sty)需另行获取，并保留其自身的声明。
- 原创文本、表格、LaTeX 和 Typst 稿件内容、论文、文档以及结果的呈现方式，在适用相关权利的范围内采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。对数值事实不主张额外限制。SHA256SUMS 是完整性索引。
- 早期的 Typst 版式改编自 *How much can a training target reveal about a hidden permutation?* 1.0.1 版的 [bounded-training-targets Typst 设计](https://github.com/Myles-AI-Research/bounded-training-targets/blob/main/paper.typ)，适用 CC BY 4.0。页眉短标题、正文、公式和表格均有变动。
- 参考文献、工具输出、依赖项和嵌入的字体子集保留各自的条款。早期版本的相关信息见 [Typst 资源声明](https://github.com/typst/typst-assets/blob/main/NOTICE)和 [Libertinus](https://github.com/alerque/libertinus)。本包不分发第三方论文、证明库、模型权重或书籍。相关条款请查阅 [EleutherAI](https://huggingface.co/EleutherAI/pythia-14m)、[Hugging Face](https://huggingface.co/HuggingFaceTB/SmolLM2-135M) 和[古腾堡计划](https://www.gutenberg.org/policy/license.html)。

---

本页为中文对照译文，不在原发布包的文件校验清单内。
