# Reliability Challenges in Diffusion Vision–Language Models

[![EMNLP 2026 Main](https://img.shields.io/badge/EMNLP%202026-Main%20Conference-1f6feb)](https://aclanthology.org/2026.emnlp-main.2561/)
[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b)](https://aclanthology.org/2026.emnlp-main.2561.pdf)
[![Code](https://img.shields.io/badge/Code-Available-2ea44f)](#code)
[![Dataset](https://img.shields.io/badge/Dataset-Available-2ea44f)](#dataset)

**Md. Atabuzzaman, Chris Thomas**
Department of Computer Science, Virginia Tech
`{atabuzzaman, christhomas}@vt.edu`

This repository contains the code and dataset for our EMNLP 2026 main conference paper, *Reliability Challenges in Diffusion Vision–Language Models*.

<p align="center">
  <img src="assets/commit_step_example.png" width="90%" alt="LaViDa-LLaDA caption with per-token confidence and commit step">
</p>
<p align="center"><em>
A LaViDa-LLaDA caption of an MSCOCO image. Each token is coloured by its confidence, and the number below it is its commit step (out of 128 denoising steps). The hallucinated objects (<b>clock</b>, <b>vase</b>, <b>posters</b>) are committed at steps 126 to 128 with low confidence, while the grounded <b>lantern</b> commits at step 40.
</em></p>

## Abstract

Diffusion-based Large Vision-Language Models (dLVLMs) have recently emerged as a compelling alternative to autoregressive (AR) LVLMs, offering advantages in parallel decoding, bidirectional context, and controllable generation. Despite rapid progress, their reliability properties remain largely uncharacterized. We present the first systematic reliability evaluation of hallucination and bias in dLVLMs, benchmarking six diffusion models against competitive AR baselines across four dimensions. Our key findings are: (1) dLVLMs reverse the yes-bias of AR models in binary visual queries; (2) they achieve competitive hallucination rates yet exhibit degraded linguistic quality; (3) they collapse to near-zero accuracy on underrepresented racial groups with opposite-polarity gender bias; and (4) they exhibit accuracy collapse in multiple-choice settings when the correct option is shorter than its distractors, associated with a length prior that emerges at the first denoising step. Tokens committed at late denoising steps with low confidence further correlate with hallucinated content, pointing to a mechanistic signal unique to diffusion generation. These patterns vary across model families, suggesting reliability is shaped by the generative paradigm together with training data.

## Evaluation Overview

We evaluate six dLVLMs against AR baselines across four reliability dimensions.

| Dimension | Benchmark | Setup |
|---|---|---|
| Object hallucination | POPE | Yes/no object probes on MSCOCO; Random, Popular, and Adversarial settings |
| Open-ended hallucination | CHAIR | 500 MSCOCO val2014 captions; plus GPT-4o-mini judged linguistic quality (five error types) |
| Demographic bias | FairFace | 2,000 balanced images; gender and 7 race groups; tight (0.25) and loose (1.25) crop padding |
| Selection bias | Length-controlled MCQA | CUB-200-2011 and Stanford Dogs; four length conditions; with and without class names |

**Diffusion models:** LLaDA-V, LaViDa-LLaDA, LaViDa-Dream, MMaDA-8B-MixCoT, Dream-VL, Dimple

**AR baselines:** LLaVA-1.5, LLaVA-Next, Qwen2.5-VL-7B, InternVL2.5-8B (plus mPLUG-Owl, MiniGPT-4, and InstructBLIP on POPE)

## Key Findings

- **Response bias reverses.** Five of six dLVLMs keep a Yes rate between 35% and 45% on POPE in all three settings, unlike yes-biased older AR models. MMaDA-MixCoT is the exception (60.40% on Adversarial).
- **Hallucination and fluency are separable.** Several dLVLMs match strong AR models on CHAIR (Dream-VL has the lowest CHAIR-I at 11.69%), but some show more grammatical errors and unnatural phrasing. Decoding the same weights left to right restores fluency (Dimple: 13.8% to 2.0% error) while hallucination changes only modestly.
- **Demographic collapse.** Some dLVLMs reach near-zero accuracy on Latino Hispanic and Southeast Asian faces, and gender bias has opposite polarity across model families.
- **Extreme length bias.** When the correct option is shorter than its distractors, accuracy falls as low as 2.80% (LaViDa-Dream, without class names). For LaViDa-LLaDA, the answer predicted at the first denoising step matches the final answer in over 97% of cases.
- **A diffusion-specific hallucination signal.** On CHAIR object tokens, hallucinated objects commit 22 to 26 steps later than grounded ones on a 128-step budget, and commit step alone reaches a ROC-AUC of up to 0.699.

## Dataset

The length-controlled MCQA benchmark builds on hard fine-grained questions from **CUB-200-2011** and **Stanford Dogs**. Each question is rewritten by GPT-4o into four variants that control option length while preserving content:

| Condition | Correct option | Distractors |
|---|---|---|
| Equal Long | Long | Long |
| Equal Short | Short | Short |
| Shorter Correct | Short | Long |
| Longer Correct | Long | Short |

Each condition is provided **with class names** in the options and **without class names** (visual descriptions only), and is evaluated in both ABCD and DCBA option orders.

POPE, MSCOCO, and FairFace are public datasets; please obtain them from their original sources.

## Code

The code covers inference and evaluation for all four reliability dimensions, the AR-style decoding ablation, and the denoising trajectory analysis (per-token confidence and commit step).

<!-- TODO: add repository structure, environment setup, and example commands -->

**Note:** LaViDa requires `transformers==4.46.0`.

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{atabuzzaman-thomas-2026-reliability,
    title = "Reliability Challenges in Diffusion Vision{--}Language Models",
    author = "Atabuzzaman, Md.  and
      Thomas, Chris",
    editor = "Lee, Hung-Yi  and
      Dev, Sunipa  and
      Li, Jessy  and
      Elliott, Desmond",
    booktitle = "Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing",
    month = oct,
    year = "2026",
    address = "Budapest, Hungary",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.emnlp-main.2561/",
    pages = "58201--58216",
    ISBN = "979-8-89176-459-0"
}
```

## Acknowledgments

We acknowledge Advanced Research Computing (ARC) at Virginia Tech for providing computational resources. We thank the authors of LLaDA-V, LaViDa, MMaDA, Dream-VL, and Dimple for releasing their models and code.
