# FAQ

## General Questions

### Can StellarAI run on Windows?
Yes. Windows is the primary development and operation environment of the project, supporting complete CPU training and inference functions natively.

### Is Linux supported?
Yes. Debian Linux is the recommended alternative environment with higher stability for long-time tasks. Ubuntu Desktop is not recommended due to redundant background services and snap mechanism defects.

### Why is GitHub Codespaces not used?
GitHub Codespaces provides limited free computing quota, unstable long-task scheduling, and uncontrollable cloud resources. Local Windows and Debian environments are more stable and flexible for this project’s development and training needs.

## Repository Questions

### What is the difference between GitHub and HuggingFace?
GitHub stores full development and training engineering files for developers; HuggingFace stores complete inference-ready model packages for end users and researchers.

### Why provide complete BPE files?
All original tokenizer construction files are open to facilitate in-depth research, tokenizer optimization, and secondary training for developers.

## Training & Inference Questions

### Why preserve two weight formats?
Safetensors is used for secure and standard deployment; PT format is used for training snapshot backup and old environment compatibility.

### How to avoid training interruption loss?
Enable regular snapshot preservation, avoid system resource preemption, and use standard English project paths.