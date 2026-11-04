# LLM Projects

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-yellow)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A collection of hands-on projects and assignments exploring Large Language Models and Generative AI techniques, completed as part of coursework at Columbia University.

---

## 📁 Repository Structure

```
LLM-projects/
├── hw2/
│   ├── problem1_chatbot_seq2seq.ipynb       # Seq2Seq chatbot implementation
│   ├── problem2_hnsw_ann.ipynb              # Approximate Nearest Neighbors (HNSW)
│   ├── problem3_multilingual_rag.ipynb      # Multilingual Retrieval-Augmented Generation
│   ├── problem4_react_agent.ipynb           # ReAct agent implementation
│   └── requirements.txt
├── hw3/
│   ├── problem1_rougeL.ipynb                # ROUGE-L evaluation metric
│   ├── problem2_finetuning.ipynb            # Model fine-tuning
│   ├── problem3_pretraining.ipynb           # Pretraining techniques
│   ├── problem4_Quantization.ipynb          # Model quantization
│   └── dialogue-summary-training-results.csv
└── hw4/
    ├── problem1_function_calling.ipynb      # LLM function calling
    ├── problem2_multi-agent.ipynb           # Multi-agent systems
    └── problem3_RL_dpo.ipynb               # Reinforcement Learning & DPO
```

---

## 🔍 Project Highlights

### Retrieval & Agents
- **Seq2Seq Chatbot**: Built a conversational chatbot using sequence-to-sequence architecture
- **HNSW Approximate Nearest Neighbors**: Implemented Hierarchical Navigable Small World graphs for fast vector search
- **Multilingual RAG**: Retrieval-Augmented Generation pipeline supporting multiple languages
- **ReAct Agent**: Reasoning + Acting agent that interleaves thinking and tool use

### Training & Evaluation
- **ROUGE-L Evaluation**: Implemented ROUGE-L scoring for text summarization evaluation
- **Fine-tuning**: Fine-tuned a pre-trained language model on a downstream task
- **Pretraining**: Explored pretraining objectives and techniques
- **Quantization**: Applied model quantization to reduce model size and inference cost

### Advanced LLM Techniques
- **Function Calling**: Enabled LLMs to call external functions and APIs
- **Multi-Agent Systems**: Coordinated multiple AI agents to solve complex tasks
- **RL & DPO**: Applied Reinforcement Learning from Human Feedback and Direct Preference Optimization

---

## 🛠️ Technologies Used

- Python, PyTorch
- Hugging Face Transformers
- LangChain
- Google Colab
- Weights & Biases (wandb)

---

## 🚀 Getting Started

Each notebook is self-contained and designed to run in Google Colab. Click any `.ipynb` file and open it directly in Colab, or clone the repo and run locally:

```bash
git clone https://github.com/YOUR_USERNAME/LLM-projects.git
cd LLM-projects
```

> **Note:** Some notebooks require API keys (e.g., OpenAI, HuggingFace). Add these as environment variables or Colab secrets before running.

---

## 👩‍💻 Author

**Maci Sekander** — Columbia University  
