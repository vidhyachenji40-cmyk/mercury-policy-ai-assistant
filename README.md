# 🛡️ Mercury Insurance AI Policy Assistant
### Generative AI & RAG Demo for Policy Analysis

## 📖 Overview
An AI-powered assistant built with **Python**, **LangChain**, and **Groq (Llama 3.3)**. It uses Retrieval-Augmented Generation (RAG) to provide 100% factual answers from 100-page insurance policy documents.

## 🛠️ Technical Stack
* **LLM:** Llama 3.3 (Groq)
* **Orchestration:** LangChain
* **Vector Store:** ChromaDB
* **Interface:** Gradio

## 🚀 Key Features
* Semantic search for complex insurance terms (Deductibles, Exclusions, etc.).
* Strict prompt engineering to prevent AI hallucinations.
* Real-time document parsing and chunking.

# 🛡️ Project Case Study: The AI Value Chain

To understand how this project works in a real-world setting, let's follow a "layman" scenario. Imagine a policyholder named **Sarah** who is stranded and needs to know her towing limits. 

Here is how each technical skill links together to solve her problem:

---

### **Step 1: The Foundation (Data Engineering)**
* **Skill:** `Python` & `PyPDFLoader`
* **The Link:** Before the AI can think, it needs data. We use Python to feed the **MERCURY AUTO INSURANCE POLICY.pdf** into the system.
* **Result:** The raw "paper" document is converted into digital text that the system can analyze.

### **Step 2: The Organization (Text Processing)**
* **Skill:** `Recursive Character Text Splitting`
* **The Link:** A 100-page document is too much for an AI to read at once. We use this skill to chop the policy into perfect, overlapping "information chunks."
* **Result:** The data is organized so the AI never loses the context of a sentence, even if it's split across pages.

### **Step 3: The Librarian (Vector Search)**
* **Skill:** `ChromaDB` (Vector Store) & `Semantic Search`
* **The Link:** We store those chunks in **ChromaDB**. When Sarah asks about "towing," this skill doesn't just look for that exact word—it understands the *meaning* (Semantic Search) and pulls the exact paragraph from **Section 7: Roadside Assistance**.
* **Result:** The system finds the "needle in the haystack" in milliseconds.

### **Step 4: The Brain (LLM Orchestration)**
* **Skill:** `LangChain` & `Groq` (Llama 3.3)
* **The Link:** **LangChain** acts as the "Manager." It takes the paragraph found by the Librarian and hands it to the **Llama 3.3** "Brain" (running on **Groq's** ultra-fast engine).
* **Result:** The AI formulates a friendly, human response based **only** on the facts it was just handed, preventing "hallucinations."

### **Step 5: The Interface (UI/UX Deployment)**
* **Skill:** `Gradio`
* **The Link:** All that complex math and logic is hidden behind a clean interface. This is the "face" of the project where Sarah types her question and sees the answer.
* **Result:** A professional, easy-to-use web link that anyone can use without knowing a single line of code.

---

## 👨‍💼 Summary for Recruiters
> "By linking **LangChain** for orchestration with **ChromaDB** for retrieval, I built a **RAG (Retrieval-Augmented Generation)** pipeline. This ensures that the **Llama 3.3** model stays grounded in the actual policy text, providing 100% accurate answers while maintaining the lightning-fast performance provided by **Groq**."  
