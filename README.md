# 🤖 Gemini Resume Assistant

An intelligent file management system powered by the **Gemini 2.5 API**. This assistant can list, read, search, and summarize resume files (PDF, DOCX, TXT) directly from your storage using advanced **Function Calling**.

---

## 🚀 Features
* **Multimodal Parsing:** Automatically extracts text from `.pdf`, `.docx`, and `.txt` files.
* **Autonomous Tool Use:** The AI decides which tool to use (e.g., `search_in_file` vs `read_file`) based on your natural language.
* **Metadata Awareness:** Tracks file sizes and modification dates for better context.
* **Automated Summarization:** Can generate and save summary files back to your directory.

---

## 🛠 Setup Instructions

### 1. Prerequisites
* A **Google Gemini API Key** (Get one at [Google AI Studio](https://aistudio.google.com/)).
* A **Google Colab** environment.

### 2. Environment Configuration
If using Google Colab, mount your Drive and set your API key in the **Secrets** (🔑) tab:
* **Secret Name:** `GOOGLE_API_KEY`
* **Notebook Access:** Enabled
Also add all the resumes from the repo to the source folder in your drive.

### 3. Installation
Install the necessary libraries for AI and document processing:
```bash
pip install -U google-generativeai pymupdf python-docx


