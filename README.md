# Apriel-H1


<a href="https://arxiv.org/abs/2511.02651" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Paper-arXiv-red.svg" alt="Static Badge"/></a>
<a href="https://huggingface.co/collections/ServiceNow-AI/apriel-h1" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/📦-Apriel--H1_Family-green" alt="Static Badge"/></a>
<a href="https://huggingface.co/ServiceNow-AI/Apriel-H1-15b-Thinker-SFT" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Hugging_Face_🤗-Apriel--H1--15b--Thinker--SFT-blue" alt="Static Badge"/></a>

<img src="./assets/images/apriel_animation.gif" width="120" alt="Apriel to Apriel-H Transformation"/>

`/ˈɑː.pri.əl/`

**Apriel-H1 inference** - vLLM plugin for the Apriel-H1 family of hybrid reasoning models.

---


## 📊 Model Overview

**Apriel-H1-15b-Thinker-SFT** is a 15B-parameter **hybrid reasoning model** combining Transformer attention and Mamba State Space layers for high efficiency and scalability. Derived from *Apriel-Nemotron-15B-Thinker* through progressive distillation, **Apriel-H1** replaces less critical attention layers with linear Mamba blocks—achieving **over 2× higher inference throughput** in vLLM with **minimal loss in reasoning, math, and coding performance**.

### Key Features

- **Model Size:** 15B parameters  
- **Context Length:** 65K (target; runtime dependent)  
- **Languages:** English (best)
- **Hybrid Transformer–SSM architecture**  
- **~2× throughput improvement** over the base Thinker model  
- **Retains strong reasoning, math, and coding capabilities**  
- **Built via efficient distillation**—no training from scratch required  

#### Technical report: <a href="./assets/Apriel-H1.pdf" target="_blank" rel="noopener noreferrer">Apriel-H1 Report</a>

### Training stack: <a href="https://github.com/ServiceNow/Fast-LLM" target="_blank" rel="noopener noreferrer">Fast-LLM</a>

### Efficient and strong among hybrids
![Throughput 1->16K](./assets/images/throughput_eval_score_vs_throughput_1-16k_annotated.png)

All models were evaluated with vllm server endpoints using FlashInfer (except for AI21-Jamba-Reasoning-3B which used FlashAttention2), mamba_cache was set to fp32 for models: NVIDIA-Nemotron-Nano-9B-v2 and AI21-Jamba-Reasoning-3B.

#### Comparing with Thinker ~2x speedup!
<img src="assets/images/apriel_h_vs_apriel_15b_eval_thrput_comparison.png" width='auto'>


## 🚧 Stay tuned for the vLLM plugin!

<!--
---

## 🛠️ Installation & Setup

### Option 1: Local Installation

#### 1. Create and activate a Python environment
```bash
uv venv --python 3.12 --seed
source .venv/bin/activate
```

#### 2. Install vLLM and the Apriel plugin
```bash
git clone git@github.com:ServiceNow/apriel.git
cd apriel
uv pip install vllm==0.10.2 --torch-backend=auto
pip install .
```

### Option 2: Docker Installation

For convenience, prebuilt Docker images are available from **GitHub Container Registry (GHCR):**

**Repository:** [https://github.com/ServiceNow/apriel](https://github.com/ServiceNow/apriel)  
**Container packages:** [https://github.com/ServiceNow/apriel/pkgs/container/apriel](https://github.com/ServiceNow/apriel/pkgs/container/apriel)

```bash
docker pull ghcr.io/servicenow/apriel:latest
# or a specific digest
docker pull ghcr.io/servicenow/apriel:sha-e41528d
```

---

## 🚀 Running the Server

### Local Execution
```bash
vllm serve \
  --model ServiceNow-AI/Apriel-H-1-15b-Thinker-SFT \
  --port 8000
```

### Docker Execution
```bash
docker run --runtime nvidia --gpus all \
    -v ~/.cache/huggingface:/root/.cache/huggingface \
    --env "HUGGING_FACE_HUB_TOKEN=$HF_TOKEN" \
    -p 8000:8000 \
    --ipc=host \
    ghcr.io/servicenow/apriel:latest \
    --model ServiceNow-AI/Apriel-H-1-15b-Thinker-SFT
```

---
-->

## 📖 Citation

```bibtex
@misc{apriel_h1_2025,
  title        = {Apriel-H1: Towards Efficient Enterprise Reasoning Models},
  author       = {ServiceNow Language Models Lab},
  archivePrefix = {arXiv},
  eprint        = {2511.02651},
  primaryClass  = {cs.LG},
  url           = {https://arxiv.org/abs/2511.02651},
  note          = {Model available at \url{https://huggingface.co/ServiceNow-AI/Apriel-H1-15b-Thinker-SFT}},
  year          = {2025}
}
```

---

## 🔗 Links

- **Model Card:** <a href="https://huggingface.co/ServiceNow-AI/Apriel-H1-15b-Thinker-SFT" target="_blank" rel="noopener noreferrer">ServiceNow-AI/Apriel-H1-15b-Thinker-SFT</a>
<!-- - **Docker Images:** <a href="https://github.com/ServiceNow/apriel/pkgs/container/apriel" target="_blank" rel="noopener noreferrer">GHCR Container Registry</a>
-->
