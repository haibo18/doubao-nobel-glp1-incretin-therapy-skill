# GLP-1 Incretin Physiology and Metabolic Therapy (Nobel-track Topic)

- Date: 2026-12-03 06:40 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved
- Languages: [中文 README](./README.md) · [English README](./README.en.md)

## Background

More than a century ago, researchers observed that gut-derived factors stimulate insulin secretion before blood glucose rises; this was named the **incretin effect**. For a long time GIP was the only known incretin and could not account for the whole effect.

Around 1983 the proglucagon gene was sequenced; its sequence hinted at a second glucagon-related peptide, later named GLP-1 and GLP-2. In 1986 Svetlana Mojsov and co-workers proposed that full-length GLP-1(1-37) might be a precursor of the active peptide GLP-1(7-37). In 1987 Mojsov, Weir and Habener showed in a perfused rat pancreas that GLP-1(7-37) potently stimulated insulin secretion (~6-fold) at a physiological concentration, whereas GLP-1(1-37) had no effect; around the same time Jens Juul Holst and colleagues confirmed by radioimmunoassay that the peptide originates in the pig small intestine. Later Daniel Drucker and others clarified the GLP-1 receptor and multi-organ physiology; Lotte Bjerre Knudsen and colleagues drove the drug development of long-acting analogs.

Awards: the 2024 Lasker-DeBakey Clinical Medical Research Award went to Joel Habener and Svetlana Mojsov (hormone discovery) and Lotte Bjerre Knudsen (long-acting drug development); the 2025 Breakthrough Prize in Life Sciences went to Daniel Drucker, Joel Habener, Jens Juul Holst, Lotte Bjerre Knudsen and Svetlana Mojsov. Given the transformative impact on type 2 diabetes and obesity treatment, the GLP-1 pathway is regarded by some observers as a future Nobel Physiology or Medicine candidate (third-party prediction, not an official statement).

## Proposition

Core open question (plain language): at a given glucose concentration, does GLP-1 receptor activation promote glucose-dependent insulin secretion, suppress glucagon, and increase satiety and delay gastric emptying through central and peripheral pathways?

Formalization target (Lean 4 stub, see `Topic.lean`): state this causal proposition inside an abstract hormone–receptor–blood-glucose model. It is currently an open goal marked with `sorry`; no proof is completed.

Unresolved points include: the detailed central neural mechanisms of appetite and weight loss, the controllability of lean-mass loss during treatment, the complete mechanisms behind long-term cardiovascular/renal/hepatic benefits, and the relative benefit–risk profile of dual/triple incretin agonists.

## Expected Contribution

Further mechanistic elucidation and translation may continue to affect: glycemic control in type 2 diabetes; long-term weight management in obesity; risk intervention for major adverse cardiovascular events (MACE), chronic kidney disease progression, heart failure with preserved ejection fraction (HFpEF), metabolic dysfunction-associated steatotic liver disease (MASLD) and obstructive sleep apnea.

## Limits and Risks

- "Nobel-track" is a topic judgment based on public research visibility, citation impact and existing Lasker/Breakthrough recognition. It is **not an award prediction**, nor an original research result of this repository.
- Attribution is contested (multiple contributors; deceased researchers cannot receive the prize); the list may change over time.
- Long-term safety, weight regain after discontinuation, muscle-mass loss and indication expansion remain under clinical observation.
- The cloud runtime has no Lean toolchain or prebuilt Mathlib cache; `Topic.lean` is limited to what the core library can express, `lake build` is **not guaranteed to pass**, and `sorry` does not denote a completed proof.

## References

1. Mojsov, Habener et al., PNAS/PMC: The discovery and development of GLP-1 based drugs that have revolutionized the treatment of obesity. https://pmc.ncbi.nlm.nih.gov/articles/PMC11441540/
2. Harvard Medical School: 2025 Breakthrough Prize for work on GLP-1. https://hms.harvard.edu/news/harvard-medical-school-researcher-wins-2025-breakthrough-prize-work-glp-1
3. PMC: The expanding benefits of GLP-1 medicines. https://pmc.ncbi.nlm.nih.gov/articles/PMC12281309/pdf/main.pdf
4. PMC: Small-Molecule GLP-1 Receptor Agonists: A Promising Pharmacological Approach. https://pmc.ncbi.nlm.nih.gov/articles/PMC12654632/
5. Third-party candidate prediction (for reference only): Forever.AI, The First Nobel Prize for Longevity. https://www.forever.ai/p/the-first-nobel-prize-for-longevity
6. 2026 Nobel laureate list (context): https://www.nobelprize.org/prizes/lists/all-nobel-prizes/

## Repository Layout

```
├── README.md          # 中文摘要
├── README.en.md       # English abstract
├── Topic.lean         # Lean 4 open-goal stub
├── lakefile.toml
├── lean-toolchain
└── CHANGELOG.md
```

## License

Documentation and code distributed under Apache-2.0; Lean 4 and Mathlib belong to their respective rights holders.
