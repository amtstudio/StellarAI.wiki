# StellarAI Wiki

StellarAI is a lightweight, from-scratch causal language model designed for CPU-friendly training and inference. This official Wiki serves as the complete documentation hub for model architecture, usage guidelines, training workflows, repository structure, and frequently asked questions.

## Repository Links
- GitHub Main Repository: https://github.com/amtstudio/StellarAI
- HuggingFace Model Repository: https://huggingface.co/AMT-Studio/StellarAI-beta-0.05b

## Core Features
- Purely self-implemented model architecture
- Full BPE tokenizer suite with complete vocabulary and merge files
- Dual weight support: PyTorch snapshot format and Safetensors secure format
- Fully compatible with Windows native environment
- Lightweight design for CPU training and inference

## Environment Specification
- Primary Development Environment: Windows
- Compatible Environment: Linux (Debian recommended)
- Not Recommended: Ubuntu Desktop, GitHub Codespaces

## Repository Division
1. GitHub Repository
Stores complete project source code, training scripts, dataset processing modules, plugin systems, and dependency configuration files for secondary development and continued training.

2. HuggingFace Repository
Stores complete inference-ready model packages, including model configuration, custom model code, official weights, and full tokenizer resources for direct model loading and inference.

## Quick Inference Example
```python
from transformers import AutoTokenizer, AutoModelForCausalLM

model_id = "AMT-Studio/StellarAI-beta-0.05b"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(
    model_id,
    trust_remote_code=True,
    device_map="cpu"
)
```

## Wiki Navigation
- Quick Start Inference
- Training Guide
- Model Architecture
- Repository & Release Specification
- FAQ
- Roadmap