<div align="center">
  <a href="https://youtu.be/g8ADk5Mzgmc">
    <img src="https://img.youtube.com/vi/g8ADk5Mzgmc/0.jpg" alt="I Tested The Open Source AI That Beats Claude 3.5 Opus | MiniMax M3 Breakdown">
  </a>
  <h3>📺 <a href="https://youtu.be/g8ADk5Mzgmc">Watch the full tutorial on YouTube</a></h3>
</div>

# MiniMax M3 - 1M Context, Native Multimodality, and Frontier Code Agents

[![Model Status](https://img.shields.io/badge/Model-Open--Weights-blueviolet?style=for-the-badge)](https://github.com/MiniMaxShare)
[![Context Window](https://img.shields.io/badge/Context-1M--Tokens-success?style=for-the-badge)](https://github.com/MiniMaxShare)
[![Architecture](https://img.shields.io/badge/Architecture-MSA--Sparse--Attention-ff69b4?style=for-the-badge)](https://github.com/MiniMaxShare)

Welcome! This repository contains the reference materials, test prompts, and resources for our YouTube video covering the newly released **MiniMax M3** model. 

MiniMax M3 is the first and only open-weight model to natively combine a massive **1-million-token context window**, **native multimodality (image & video)**, and **frontier-level agentic and coding capabilities**.

---

## 🌟 Key Features of MiniMax M3

1. **MiniMax Sparse Attention (MSA)**
   - MSA is a clean, hardware-friendly, and highly extensible sparse attention mechanism.
   - It partitions the Key-Value (KV) cache into precise blocks to achieve higher effective context coverage compared to DSA and MoBA.
   - Uses a novel **"KV outer gather Q"** operator-level optimization, reading each block only once with contiguous memory access.
   - **Performance Boost:** 4× faster than open-source Flash-Sparse-Attention. At 1M context, M3's per-token compute is just **1/20th** of the previous generation, achieving a **9× speedup in prefilling** and **15× speedup in decoding**.

2. **Native Multimodality from Step 0**
   - Trained on interleaved multimodal data from the ground up, allowing text and visual representations to merge deeply in semantic space.
   - The data pipeline has been scaled to handle **100 trillion tokens** of naturally interleaved text, image, and video content.

3. **Frontier Coding & Agentic Behavior**
   - Developed using an **interactive user simulator framework** that mimics real developer collaboration patterns (clarifying requirements, task-switching, continuous feedback loop) rather than simple single-turn instruction following.
   - Reaches state-of-the-art benchmarks on agentic tasks and software engineering.

### 📊 Benchmark Performance

| Benchmark | MiniMax M3 Score | Notes / Comparison |
| :--- | :---: | :--- |
| **SWE-Bench Pro** | **59.0%** | Surpasses GPT-4o and Gemini 1.5 Pro, approaches Claude 3.5 Sonnet |
| **Terminal-Bench 2.1** | **66.0%** | Measures capability in executing terminal commands and shell tasks |
| **SWE-fficiency** | **34.8%** | Measures code generation efficiency and resource consumption |
| **KernelBench Hard** | **28.8%** | Low-level OS kernel optimization tasks |
| **MCP Atlas** | **74.2%** | Protocol execution and tool-calling agent capabilities |
| **SVG-Bench** | *Top Tier* | Evaluates raw SVG generation, surpassing Claude 3.5 Sonnet |
| **OmniDocBench** | *Top Tier* | Multimodal document parsing, scoring above Gemini 1.5 Pro |
| **Claw-Eval** | *Highest Score* | End-to-end evaluation for autonomous desktop-operating agents |

---

## 🧪 The 5 Test Prompts

Test these exact prompts to experience MiniMax M3's capabilities yourself. Copy and paste them into the chat interface along with the indicated attachments.

### 1. Long Context Retrieval (Testing the 1M Context Window)
*This test evaluates how well M3 can retrieve specific information buried inside a massive wall of text without losing context.*

* **The Prompt:**
  ```text
  I have attached the complete text of Frankenstein. Please summarize the events of Chapter 5 in exactly three bullet points. Then, tell me the exact first sentence of Chapter 6.
  ```
* **Attachment Needed:** Download the raw UTF-8 text file from Project Gutenberg and attach it to your prompt.
  * 📥 **Download Link:** [Project Gutenberg: Frankenstein (Plain Text UTF-8)](https://www.gutenberg.org/files/84/84-0.txt) *(Right-click and choose "Save Link As..." to save as a `.txt` file)*

---

### 2. Native Multimodality (Testing Visual Understanding)
*Tests M3's ability to map visual structures, arrows, and labels to a logical explanation.*

* **The Prompt:**
  ```text
  I have attached a diagram of a computer network architecture. Based strictly on the visual elements, arrows, and labels in this image, explain the step-by-step flow of how the different components interact with each other in plain English.
  ```
* **Attachment Needed:** Download the SVG/PNG diagram and attach it.
  * 📥 **Download Link:** [Wikimedia Commons: Client-Server Model Diagram](https://upload.wikimedia.org/wikipedia/commons/3/3b/Client-server-model.svg) *(Right-click and save as `.svg` or `.png`)*

---

### 3. Agentic Data Processing (Testing Data & Coding Skills)
*Tests if M3 can accurately read a dataset structure and write the correct code to analyze it.*

* **The Prompt:**
  ```text
  I have attached the open-source Iris dataset. Act as a beginner-friendly data analyst. Write a Python script using the pandas library to load this dataset and calculate the average 'sepal_length' specifically for the 'setosa' species. Explain what each line of your code does.
  ```
* **Attachment Needed:** Save the raw CSV data and attach it.
  * 📥 **Download Link:** [GitHub: Seaborn Iris Dataset CSV](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv) *(Right-click and save as `iris.csv`)*

---

### 4. Code Generation & Empathy (Testing Beginner Explanations)
*Tests the model's logic formatting and its ability to adapt its tone for a beginner.*

* **The Prompt:**
  ```text
  Write a Python function that takes a list of numbers and returns a new list with all the duplicate numbers removed, while keeping the original order. Explain how the code works line-by-line as if I am a beginner who just started learning Python yesterday.
  ```
* **Attachment Needed:** *None.*

---

### 5. Constraint Following & Reasoning (Testing Architecture Knowledge)
*Tests how well the model follows strict formatting constraints while explaining its own MSA architecture.*

* **The Prompt:**
  ```text
  Explain the concept of 'Sparse Attention' in AI to a high school student using an analogy of trying to find answers in a 1,000-page textbook. You must follow these strict rules: Keep the entire response under 100 words, do not use any advanced technical jargon, and make the very last sentence a question.
  ```
* **Attachment Needed:** *None.*

---

## 🛠️ Real-World Capability Highlights

During internal testing, MiniMax M3 accomplished two highly impressive tasks:
* **Independent Paper Reproduction:** M3 was given the ICLR 2025 Outstanding Paper *Learning Dynamics of LLM Finetuning*. Utilizing its 1M context, multimodal parsing, and agentic capabilities, the model ran autonomously for **12 hours**, produced **18 commits**, generated **23 experimental figures**, and successfully replicated the core SFT and DPO findings of the original paper.
* **CUDA Kernel Optimization:** Demonstrated the ability to analyze low-level code, write optimized CUDA kernels, and run iterative benchmark testing to maximize compute efficiency.

---

## 📂 Repository Structure
```bash
.
├── .gitignore
└── README.md   # This video guide and test bench
```

## 🏷️ Keywords
`MiniMax M3` `MiniMax Sparse Attention` `MSA Architecture` `Open Weights LLM` `1M Context Window` `Agentic AI` `SWE-Bench Pro` `Multimodal LLM` `AI Coding Agent` `Local LLM Tutorial` `MiniMax Code API` `Free Open Source LLM`
