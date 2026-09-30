# Model Architecture

This document details the structural design, tokenizer system, and weight specifications of the StellarAI model.

## Core Architecture
StellarAI is a custom-built autoregressive causal language model. The entire model structure is self-implemented in `modeling_stellarai.py`, relying on `trust_remote_code` for standard Transformers library loading.

## Configuration File
`config.json` defines all hyperparameters of the model, including network layer count, embedding dimension, attention settings, and normalization parameters.

## Tokenizer System
StellarAI adopts a complete BPE tokenization system with full open-source resources:
- tokenizer.json: Integrated tokenizer runtime configuration
- vocabulary.json: Independent complete vocabulary file
- merges.txt: Original BPE merge rule file

The project fully exposes the underlying tokenizer construction files, supporting secondary optimization and retraining of the tokenizer.

## Weight Format Specification
Two standard weight formats are provided for full compatibility:
1. Safetensors
- Official recommended format
- Secure execution, no arbitrary code execution risks
- Standard for HuggingFace ecosystem deployment

2. PyTorch PT Snapshot
- Native PyTorch format
- Compatible with old-version training and inference environments
- Used for training cycle snapshot preservation

## Model Features
- Lightweight parameter scale, friendly to CPU operation
- Complete independent structural implementation without off-the-shelf skeleton nesting
- Decoupled tokenizer and model weights for flexible iteration