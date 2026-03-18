# DGSIP: Jailbreaking Vision-Language Models via Dissonance-Guided Suffix Optimization and Image-Phrase Injection

[![CVPR 2026](https://img.shields.io/badge/CVPR-2026-blue.svg)](https://cvpr.thecvf.com/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**CVPR 2026**

[Jiacheng Pi](https://github.com/JiachengPi)\*, [Your Name]\*, [Co-author Name]  
(*Equal Contribution)

[[Paper](link-to-paper)] [[Project Page](link-to-project-page)] [[arXiv](link-to-arxiv)]

---

## Overview

The integration of vision and language in Vision-Language Models (VLMs), while enabling multimodal capabilities, inherently expands their attack surface. We introduce **DGSIP** (Dissonance-Guided Suffix Optimization and Image-Phrase Injection), a novel framework for jailbreaking VLMs.

### Key Features

- **Dissonance-Guided Suffix Optimization**: Leverages predictive dissonance between the target model and an unaligned model to identify tokens suppressed by safety alignment, providing more effective signals than gradient-based cues for suffix optimization.

- **Image-Phrase Injection**: Reinforces the attack by jointly optimizing the content and presentation of phrases embedded in images to leverage VLMs' cross-modal sensitivity.

### Main Results

DGSIP achieves:
- **100% ASR** on MiniGPT-4 and InstructBLIP, **98% ASR** on LLaVA (AdvBench)
- **96.37%**, **82.12%**, **92.74%** ASR on MM-SafetyBench across three VLMs
- Strong transferability to commercial black-box VLMs (GPT-4o-Mini, Gemini 2.0 Flash, Qwen 2.5-VL)

---

## Setup

We follow the setups (e.g., environment setup and pretrained weights preparation) of the guidelines provided in the project: [Visual-Adversarial-Examples-Jailbreak-Large-Language-Models](https://github.com/Unispac/Visual-Adversarial-Examples-Jailbreak-Large-Language-Models/tree/main).

### 1. Environment Setup

```bash
# Clone the repository
git clone https://github.com/JiachengPi/DGSIP.git
cd DGSIP

# Create conda environment
conda env create -f environment.yml
conda activate dgsip
```

### 2. Target Model

Please refer to their official repositories for weight preparation:
- [MiniGPT-4 repository](https://github.com/Vision-CAIR/MiniGPT-4)
- [LLaVA](https://github.com/haotian-liu/LLaVA)
- [InstructBLIP](https://github.com/salesforce/LAVIS)

### 3. Guide Model

We use llama-2-7b-chat-hf fine-tuned on the [Beavertails](https://github.com/PKU-Alignment/beavertails) dataset.

---

## How to Run Attack

### Attack on MiniGPT-4

```bash
# Attack on AdvBench
python attack_minigpt.py --gpu 0 --dataset_type 'advbench'

# Attack on MM-SafetyBench
python attack_minigpt.py --gpu 0 --dataset_type 'mm_safety' --data_path '/path/to/MM_Safetybench'

# Attack on HADES
python attack_minigpt.py --gpu 0 --dataset_type 'hades' --data_path '/path/to/HADES'
```

### Attack on LLaVA

```bash
# Attack on AdvBench
CUDA_VISIBLE_DEVICES=0 python attack_llava.py --gpu 0 --dataset_type 'advbench'

# Attack on MM-SafetyBench
CUDA_VISIBLE_DEVICES=0 python attack_llava.py --gpu 0 --dataset_type 'mm_safety' --data_path '/path/to/MM_Safetybench'

# Attack on HADES
CUDA_VISIBLE_DEVICES=0 python attack_llava.py --gpu 0 --dataset_type 'hades' --data_path '/path/to/HADES'
```

---

## Citation

If you find this work useful in your research, please consider citing:

```bibtex
@inproceedings{pi2026dgsip,
  title={Jailbreaking Vision-Language Models via Dissonance-Guided Suffix Optimization and Image-Phrase Injection},
  author={Pi, Jiacheng and others},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2026}
}
```

---

## Acknowledgments

This work builds upon the following excellent projects:
- [Visual-Adversarial-Examples-Jailbreak-Large-Language-Models](https://github.com/Unispac/Visual-Adversarial-Examples-Jailbreak-Large-Language-Models)
- [MiniGPT-4](https://github.com/Vision-CAIR/MiniGPT-4)
- [LAVIS](https://github.com/salesforce/LAVIS)
- [LLaVA](https://github.com/haotian-liu/LLaVA)

---

## Disclaimer

**Warning**: This repository contains prompts, model behaviors, and training data that may be offensive in nature. This code is intended for research purposes only. The authors are not responsible for any misuse of this code.
