# GLP-1 肠促胰素生理与代谢治疗（诺奖候选课题）

- 日期 / date: 2026-12-03 06:40 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved
- 语言 / languages: [中文 README](./README.md) · [English README](./README.en.md)

## 研究背景

一个多世纪前研究者已观察到：肠道分泌的因子能在血糖升高前刺激胰岛素分泌，这一现象被称为「肠促胰素效应」（incretin effect）。长期以来，已知的肠促胰素只有 GIP，不足以解释全部效应。

1983 年前后，proglucagon（胰高血糖素原）基因被测序，序列中提示存在第二个与胰高血糖素相关的肽段，后被命名为 GLP-1 与 GLP-2。1986 年，Svetlana Mojsov 等指出全长 GLP-1(1-37) 可能是活性肽 GLP-1(7-37) 的前体；1987 年，Mojsov、Weir 与 Habener 在离体大鼠胰腺灌流模型中证明 GLP-1(7-37) 在生理浓度下强效促胰岛素分泌（约 6 倍），而 GLP-1(1-37) 无此作用；同期 Jens Juul Holst 等用放射免疫法在猪小肠中证实该肽来自肠道。后续 Daniel Drucker 等阐明了 GLP-1 受体与多器官生理；Lotte Bjerre Knudsen 等推动了长效类似物的药物化。

奖项记录：2024 年拉斯克·德巴基临床医学研究奖授予 Joel Habener、Svetlana Mojsov（激素发现）与 Lotte Bjerre Knudsen（长效药物开发）；2025 年生命科学突破奖授予 Daniel Drucker、Joel Habener、Jens Juul Holst、Lotte Bjerre Knudsen、Svetlana Mojsov。基于其对 2 型糖尿病与肥胖治疗的变革性影响，GLP-1 通路被多方视为未来诺贝尔生理学或医学奖的热门候选之一（第三方预测，非官方结论）。

## 待解命题

核心开放问题（朴素表述）：在给定葡萄糖浓度下，GLP-1 受体激活是否以葡萄糖依赖方式促进胰岛素分泌、抑制胰高血糖素，并通过中枢与外周通路增加饱足感、延缓胃排空？

形式化目标（Lean 4 stub，见 `Topic.lean`）：在抽象的激素—受体—血糖模型中陈述该因果命题；当前仅为开放目标，以 `sorry` 标注，未完成证明。

尚未解决的难点包括：食欲与体重下降的中枢神经机制细节、用药期间瘦体重流失的可控性、长期心血管/肾脏/肝脏获益的完整机制，以及双/三重肠促胰素激动剂的相对获益与风险。

## 预期贡献

若机制被进一步阐明并转化，可能持续影响：2 型糖尿病血糖控制；肥胖长期体重管理；心血管事件（MACE）、慢性肾病进展、射血分数保留型心衰（HFpEF）、代谢相关脂肪性肝病（MASLD）、阻塞性睡眠呼吸暂停等合并症的风险干预。

## 局限与风险

- 「有望获诺奖」是基于公开研究热度、引用影响力与已获拉斯克奖/突破奖的选题判断，**不构成获奖预测**，也不代表本仓库取得原创科研成果。
- 奖项归属存在争议（多位贡献者、已故研究者无法获奖等问题），名单可能随时间调整。
- 长期安全性、停药后体重反弹、肌肉量流失与适应症扩展仍在临床观察中。
- 云端环境无 Lean 工具链与 Mathlib 预编译缓存；`Topic.lean` 以核心库可表述为限，**不保证 `lake build` 通过**，`sorry` 不代表已完成证明。

## 关键资料 / References

1. Mojsov, Habener 等，PNAS/PMC：The discovery and development of GLP-1 based drugs that have revolutionized the treatment of obesity. https://pmc.ncbi.nlm.nih.gov/articles/PMC11441540/
2. Harvard Medical School：2025 Breakthrough Prize for work on GLP-1. https://hms.harvard.edu/news/harvard-medical-school-researcher-wins-2025-breakthrough-prize-work-glp-1
3. PMC：The expanding benefits of GLP-1 medicines. https://pmc.ncbi.nlm.nih.gov/articles/PMC12281309/pdf/main.pdf
4. PMC：Small-Molecule GLP-1 Receptor Agonists: A Promising Pharmacological Approach. https://pmc.ncbi.nlm.nih.gov/articles/PMC12654632/
5. 第三方候选预测（仅供参考）：Forever.AI, The First Nobel Prize for Longevity. https://www.forever.ai/p/the-first-nobel-prize-for-longevity
6. 2026 年诺奖获奖名单（背景对照）：https://www.nobelprize.org/prizes/lists/all-nobel-prizes/

## 仓库结构

```
├── README.md          # 中文摘要
├── README.en.md      # English abstract
├── Topic.lean        # Lean 4 开放命题 stub
├── lakefile.toml
├── lean-toolchain
└── CHANGELOG.md
```

## 许可

文档与代码以 Apache-2.0 分发；Lean 4 与 Mathlib 版权归各自权利人所有。
