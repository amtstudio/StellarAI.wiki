# Training Guide

This document covers the official training workflow, environment requirements, snapshot policies, and platform specifications for StellarAI.

## Training Environment
- Primary Platform: Windows CPU native training
- Optional Platform: Debian Linux (higher resource stability)
- Not Recommended: Ubuntu Desktop, virtual machine heavy virtualization overhead

## Training Configuration
- Training mode: Pure CPU training
- Snapshot strategy: Periodic best checkpoint and finetune snapshot preservation
- Optimizer and scheduler: Standard cosine annealing warmup schedule

## Training File Source
All training scripts, dataset processing logic, and hyperparameter configurations are hosted in the GitHub main repository. The HuggingFace repository only retains inference-ready model resources.

## Training Operation Rules
1. Preserve checkpoint snapshots regularly to prevent progress loss from unexpected interruptions
2. Disable redundant system background services during long-cycle training
3. Use pure English paths for all project directories
4. Avoid frequent system resource preemption during training

## Environment Comparison
- Windows: Convenient for development and daily training, sufficient for small-scale model iteration
- Debian Linux: Cleaner resource scheduling, more stable for ultra-long training cycles
- Virtual machine deployment will introduce performance loss, not mandatory for this project