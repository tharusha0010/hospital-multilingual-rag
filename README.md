<img width="1803" height="766" alt="Screenshot 2026-12-25 112912" src="https://github.com/user-attachments/assets/47d99c7d-5edf-4815-a307-19126d89f061" />
<img width="1917" height="887" alt="Screenshot 2026-12-25 112006" src="https://github.com/user-attachments/assets/d1bef84f-2214-472a-a4e2-ef24053c1080" />
# 🏥 Hospital Multilingual RAG System

An offline, privacy-preserving **Retrieval-Augmented Generation (RAG)** web application built with **Streamlit**, **FAISS**, **SQLite**, and **Ollama (`gemma3:4b`)**. It answers hospital and patient-facing inquiries strictly in the language of the user's query—**English**, **Sinhala (සිංහල)**, or **Tamil (தமிழ்)**—without relying on external cloud APIs.

---

## ✨ Features

- **Offline & Privacy-Preserving:** Runs locally using Ollama (`gemma3:4b`) so sensitive healthcare queries stay on your machine.
- **Multilingual Support:** Automatically detects and responds in **English**, **Sinhala**, and **Tamil**.
- **Dense Semantic Retrieval:** Uses `intfloat/multilingual-e5-base` embeddings with **FAISS** (`faiss-cpu`) for fast similarity search.
- **Local Structured Storage:** Manages hospital records and metadata in a local **SQLite** database (`hospital.db`).
- **Interactive Web UI:** Built with **Streamlit**, featuring one-click sample questions in all three languages, chunk retrieval inspection, language detection metadata, and a built-in Hospital Database Explorer.

---

## 📸 Screenshots

### 1. Home Interface
Clean Streamlit web UI with readiness status, one-click sample prompts in English, Sinhala, and Tamil, and a multilingual chat input bar.



### 2. Multilingual RAG Chat Output
Accurate, grounded single-language responses in English, Sinhala, and Tamil powered by `gemma3:4b`, showing 5 retrieved chunks, detected language metadata (`lang detected: ta`), and response time (`22.7s`).



---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend UI** | Streamlit |
| **LLM Inference** | Ollama (`gemma3:4b`) |
| **Embedding Model** | `intfloat/multilingual-e5-base` (`sentence-transformers`) |
| **Vector Store** | FAISS (`faiss-cpu`) |
| **Database** | SQLite (`hospital.db`) |
| **Runtime** | Python 3.12 (recommended; `<3.15` required for `faiss-cpu`) |

---

## 📁 Project Structure

```text
hospital-multilingual-rag/
├── screenshots/        # UI & demo output screenshots for README
├── venv/               # Local Python 3.12 virtual environment (gitignored)
├── .gitignore          # Excludes venv and local generated database/index files
├── app.py              # Self-contained Streamlit app & RAG pipeline
├── hospital.db         # Auto-generated SQLite hospital database (gitignored)
├── README.md           # Project documentation
└── requirements.txt    # Python dependencies
```

---

## 🚀 Setup & Installation

### 1. Prerequisites
- **Python 3.12** (Python 3.15+ is not yet compatible with `faiss-cpu`)
- **Ollama** installed locally with the `gemma3:4b` model pulled:
  ```powershell
  ollama pull gemma3:4b
  ```

### 2. Clone the Repository
```powershell
git clone [https://github.com/tharusha0010/hospital-multilingual-rag.git](https://github.com/tharusha0010/hospital-multilingual-rag.git)
cd hospital-multilingual-rag
```

### 3. Create Virtual Environment & Install Dependencies
```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 4. Run the Application
Make sure Ollama is running, then launch Streamlit:
```powershell
streamlit run app.py
```
Open your browser at **`http://localhost:8501`**.

> **Note:** On the first run, `intfloat/multilingual-e5-base` (~1.11 GB) will be downloaded from Hugging Face and cached locally.

---

## 💬 Example Queries

| Language | Query | Sample Output |
| :--- | :--- | :--- |
| **English** | `Who is the cardiologist?` | `Dr. Amara Perera` |
| **Sinhala** | `ෆාමසිය කීයට වහනවාද?` | `සඳුදා සිට ඉරිදා 7am-10pm.` |
| **Tamil** | `மருந்தகம் எந்த நேரம் திறக்கும்?` | `திங்கள் முதல் ஞாயிறு வரை 7am-10pm.` |



## 👤 Author

**Tharusha Ariyarathna** 
BSc (Hons) in Computer Engineering — General Sir John Kotelawala Defence University (KDU)  
GitHub: [@tharusha0010](https://github.com/tharusha0010)
