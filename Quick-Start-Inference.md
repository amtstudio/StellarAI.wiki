# Quick Start Inference

This document describes the standard workflow for loading and running StellarAI for text inference on Windows and Linux environments.

## Environment Dependencies
Install all required packages via the official dependency list:
```bash
pip install -r requirements.txt
```

## Full Inference Code
```python
from transformers import AutoTokenizer, AutoModelForCausalLM

def main():
    model_name = "AMT-Studio/StellarAI-beta-0.05b"
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForCausalLM.from_pretrained(
        model_name,
        trust_remote_code=True,
        device_map="cpu"
    )

    prompt = "Input your query here"
    inputs = tokenizer(prompt, return_tensors="pt")
    outputs = model.generate(**inputs, max_new_tokens=128)
    print(tokenizer.decode(outputs[0], skip_special_tokens=True))

if __name__ == "__main__":
    main()
```

## File Composition for Inference
The HuggingFace repository provides all complete files for standalone inference:
- config.json: Model structural configuration
- modeling_stellarai.py: Custom model implementation
- tokenizer.json: Integrated tokenizer configuration
- vocabulary.json: Complete vocabulary definition
- merges.txt: BPE merge rule file
- model.safetensors: Secure official model weights

## Environment Notes
- Windows: Native full support, stable for daily inference
- Linux: Higher stability for long-running tasks, Debian preferred
- Avoid non-standard system paths and Chinese directory names
- Close redundant background processes during long inference tasks