# LLM Fine-Tuning, Distillation & Inference Repository

This repository is a **structured learning workspace** for understanding and implementing modern **Large Language Model (LLM)** workflows, including fine-tuning, parameter-efficient training, knowledge distillation, and local inference.

The focus is on **architectural clarity**, **correct training paradigms**, and **industry-aligned practices** rather than isolated notebooks.

---

## Repository Structure
finetuning/
├── decoder_only_llms/
├── encoder_only_models/
├── seq2seq_models/
├── knowledge_distillation/
├── inference/
│ └── ollama/
└── shared_utils/


Each directory represents a **distinct model architecture or training strategy**.

---

## 1. `decoder_only_llms/`

**Architecture:** Decoder-only Transformer (autoregressive)

**Examples**
- GPT-2 / GPT-Neo
- LLaMA
- Mistral
- DeepSeek (distilled variants)

**Use Cases**
- Text generation
- Chat systems
- Code generation
- Instruction-following models

**Techniques Implemented**
- Full fine-tuning (small models)
- LoRA (Low-Rank Adaptation)
- QLoRA (4-bit fine-tuning)

**Key Concepts**
- Causal language modeling
- Autoregressive decoding
- VRAM optimization
- Parameter-efficient fine-tuning

---

## 2. `encoder_only_models/`

**Architecture:** Encoder-only Transformer (bidirectional)

**Examples**
- BERT
- RoBERTa
- DistilBERT

**Use Cases**
- Text classification
- Sentiment analysis
- Semantic similarity
- Embedding generation

**Key Concepts**
- CLS token representation
- Cross-entropy loss
- Fine-tuning for downstream tasks
- Representation learning

---

## 3. `seq2seq_models/`

**Architecture:** Encoder–Decoder Transformer

**Examples**
- T5
- BART
- Whisper (speech-to-text)

**Use Cases**
- Summarization
- Translation
- Question answering
- Speech recognition (audio → text)

**Key Concepts**
- Encoder–decoder attention
- Teacher forcing
- Sequence-to-sequence loss
- Multimodal inputs (audio + text)

---

## 4. `knowledge_distillation/`

**Purpose:** Model compression and efficiency

**Concept**
Train a **smaller student model** to mimic a **larger teacher model**, reducing inference cost while retaining performance.

**Distillation Types**
- Logit-based distillation (KL divergence)
- Sequence-level distillation
- Instruction distillation for LLMs

**Use Cases**
- Large → small model transfer
- Faster inference
- Deployment-friendly models

**Key Concepts**
- Temperature scaling
- Soft targets
- Teacher–student training pipelines

---

## 5. `inference/ollama/`

**Tool:** Ollama (local LLM runtime)

**Purpose**
- Run LLMs locally for inference
- Test prompts and behaviors
- Serve quantized models offline

**Important Notes**
- Ollama is **inference-only**
- No training or fine-tuning happens here
- Uses GGUF / quantized models

**Typical Contents**
- `Modelfile`
- Prompt test cases
- Local inference scripts

---

## 6. `shared_utils/`

**Purpose**
Reusable components shared across projects.

**Examples**
- Dataset loaders
- Tokenization utilities
- Training helpers
- Evaluation metrics
- Configuration files

---

## Learning Objectives

By completing the projects in this repository, the goals are to:

- Understand **Transformer architectures** deeply
- Implement **LoRA and QLoRA** correctly
- Apply **knowledge distillation** in practice
- Differentiate between **training vs inference**
- Build **deployment-ready LLM pipelines**

---

## Scope and Philosophy

- Focus on **correct fundamentals**
- Prefer **small, complete projects** over large unfinished ones
- Mirror **real-world LLM system design**
- Avoid black-box usage without understanding

---

## Notes

- Training is done using **PyTorch + Hugging Face**
- Inference may use **Ollama**, **Transformers**, or custom runtimes
- Models are selected based on **hardware constraints**

---

## Disclaimer

This repository is intended for **learning and experimentation**.  
It is not a production-ready system.

---
