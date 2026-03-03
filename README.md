# VLMs from Scratch

An end-to-end, first-principles implementation of Vision-Language Models across six progressive modules — from CNNs and Vision Transformers to multimodal fusion, CLIP-style contrastive pretraining, cross-attention alignment, and multimodal instruction tuning.

---

## 🎯 Objective

This repository documents a structured journey of building Vision-Language Models (VLMs) from the ground up.

The goal is not just to use pretrained models, but to understand and implement the core mechanisms that power modern multimodal systems.

By the end of this repository, we will have implemented:

- Convolutional Neural Networks (CNNs)
- Vision Transformers (ViT)
- Multimodal Fusion Architectures
- CLIP-style Contrastive Pretraining
- Cross-Attention & Token Alignment
- Multimodal Instruction Tuning (LLaVA-style)

---

# 📚 Course Structure (6 Pods)

## 1️⃣ Vision Encoders — From Convolutions to Vision Transformers
- Convolution from scratch
- CNN architecture fundamentals
- Patch embeddings
- Self-attention
- Minimal Vision Transformer implementation

## 2️⃣ Vision Transformers from Scratch
- ViT paper breakdown
- Multi-head attention implementation
- Transformer encoder blocks
- Training and evaluation

## 3️⃣ Multimodal Fusion Architectures
- Early fusion vs late fusion
- Cross-modal attention
- Designing vision-text bridges

## 4️⃣ Contrastive Pretraining (CLIP-style)
- Contrastive loss
- Image-text alignment
- Shared embedding space learning
- Zero-shot behavior

## 5️⃣ Cross-Attention & Token Alignment
- Cross-attention mechanics
- Vision-to-language projection
- Token-level alignment
- Building vision-aware LLM interfaces

## 6️⃣ Multimodal Instruction Tuning
- LLaVA-style visual instruction tuning
- Supervised fine-tuning
- Alignment of vision encoder with language model
- End-to-end multimodal reasoning

---

# 🧠 Repository Structure
```
vlms-from-scratch/
│
├── notes/ # Handwritten-style conceptual summaries
├── notebooks/ # Implementation notebooks per pod
├── casestudy/ # Real-world applied case studies
└── README.md
```
---
# 🚀 Status

Currently working through:

- [x] Pod 1 – Vision Encoders
- [ ] Pod 2 – Vision Transformers from Scratch
- [ ] Pod 3 – Multimodal Fusion
- [ ] Pod 4 – Contrastive Pretraining
- [ ] Pod 5 – Cross-Attention & Token Alignment
- [ ] Pod 6 – Multimodal Instruction Tuning

---

# 🙏 Acknowledgment

This repository is developed alongside the **VLMs from Scratch** program by **Vizuara AI Pods**.

The structure and progression of the modules are inspired by their curriculum, while all implementations, experiments, and documentation in this repository are independently written and maintained as part of my learning journey.

---