# Repository & Release Specification

This document clarifies the functional division, file composition, and release strategy of the GitHub repository and HuggingFace repository.

## GitHub Main Repository
Position: Full project engineering repository for developers
Included content:
- Complete project source code
- Training scripts and dataset processing modules
- Plugin system and extended functional modules
- requirements.txt environment dependency list
- Project configuration and development auxiliary files

Usage scenario: Secondary development, continued training, function expansion, project research.

## HuggingFace Model Repository
Position: Complete inference-ready model release repository
Included content:
- Custom model definition file
- Model configuration file
- Full tokenizer suite
- Official Safetensors weights
- Standard project README

Usage scenario: Direct model loading, quick inference, model effect verification, academic research.

## Release Strategy
- GitHub Release: Provides PT format training snapshots and project package archives
- HuggingFace Update: Synchronizes official stable Safetensors weights and complete model files
- All released versions retain complete backward compatibility

## Core Division Principle
GitHub focuses on development and training engineering; HuggingFace focuses on model deployment and inference. The two repositories cooperate to cover the full process of development, training, and application.