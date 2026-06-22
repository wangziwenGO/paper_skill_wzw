# wzw-PaperWriting

学术论文逐章写作与润色技能，为 Claude Code 平台构建。通过 ITCS-PINN 论文（物理学引导的 inverted Transformer 传染病预测框架）的完整修订过程逐步积累而成。

## 覆盖范围

| 章节 | 参考文件 | 核心方法论 |
|------|---------|-----------|
| **Introduction（引言）** | `intro-structure.md` + `contribution-writing.md` | 应用驱动开篇 → 三段挑战命名 → 问题—机制贡献框架 |
| **Related Work（相关工作）** | `related-work.md` | 主题式分节，架构物理 vs 损失物理 gap，不以 "Therefore, this study proposes" 收尾 |
| **Methodology（方法）** | `methodology.md` | Problem Formulation 先行，符号化维度（`d_h` 而非 32），`L_pred + λ_obs·L_obs`（非 `L_pred + η·L_phys`），无 AI 列表 |
| **Experiments（实验）** | `experiments.md` | 标准三层 + 每个声明模块一个机制验证实验 + 观察→机制→创新 三段写作 |
| **Conclusion（结论）** | `conclusion.md` | 贡献+证据 → 局限→未来工作，overclaim 清单，机制验证 ≠ 可解释性 |
| **全论文共享** | `language-spec.md` | 6 条禁令 + 段落规则 + 11 条自查清单 |

## 语言禁令（全论文强制执行）

1. **禁止 em-dash**（`---`）：用逗号、句号或更短的句子替代
2. **禁止 AI 复合词**：3+ 连字符堆叠的名词短语（如 "observation-recovery closed-loop"）必须拆分为从句
3. **禁止括号解释**：完整句子后不跟带括号的补充解释
4. **禁止空泛强调词**："significantly"、"superior"、"highly"、"markedly" 等，用具体数字替代
5. **禁止名词短语段首**：每段必须以完整的主谓结构开头
6. **禁止机械枚举**："First... Second... Third..." 不用作默认段落结构

## 各章核心原则

### Introduction
- P1 以真实决策需求开篇，不以教科书背景开篇
- COVID-19 作为动机放在前两句
- P3 只命名挑战，不包含解决方案
- 贡献用 "We address [Problem] by [Mechanism] (Section X)"，不用 "We propose Module X"

### Related Work
- 不是 Introduction P2 的加长版
- 三个主题子节：领域方法 → 通用 ML → 物理+数据桥梁
- Gap 总结只说缺什么，不说 "Therefore, this study proposes"

### Methodology
- 强制顺序：Problem Formulation → Framework Overview → Module Details → Training Objective
- 所有维度用符号（`d_h`、`V`），不用硬编码数字（32、13）
- 损失函数必须匹配代码实现

### Experiments
- 每一模块对应一个机制验证实验
- 可视化描述：观察（定量数字）→ 机制（具体模块操作）→ 创新（独特好处）
- "optimal" 而非 "recommended" 超参数
- 单列表格用 `\resizebox{\columnwidth}{!}{...}` 防溢出

### Conclusion
- 两段式：P1 贡献+证据 / P2 局限→未来工作
- 不自夸（禁止 "innovatively"、"remarkably"）
- 机制验证 ≠ 可解释性（overclaim 红线）
- 局限不用 "single-disease" 措辞

## 目录结构

```
wzw-PaperWriting/
├── SKILL.md                     # 主路由文件（260 行）
├── README.md                    # 本文件
└── references/
    ├── language-spec.md         # 语言规范（全论文共享）
    ├── intro-structure.md       # 引言段落结构
    ├── contribution-writing.md  # 贡献写法（问题—机制框架）
    ├── related-work.md          # 相关工作结构
    ├── methodology.md           # 方法章节结构
    ├── experiments.md           # 实验设计与写作
    ├── conclusion.md            # 结论写法
    └── revision-examples.md     # 修改前后对照实例
```

## 使用方式

将本仓库克隆到 Claude Code 的 skills 目录下，通过 `/wzw-PaperWriting` 或中文触发词（引言润色、实验设计、方法章节等）调用。

## 构建过程

此技能通过 ITCS-PINN 论文的完整逐章修订逐步构建：
- 每完成一章的润色，将该章发现的问题模式和写作规则编码到对应的 reference 文件
- SKILL.md 随章节累积同步更新故障模式表和路由表
- 所有规则均来源于实际审阅中的具体修改决策，非抽象写作建议
