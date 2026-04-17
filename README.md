<div align="center">

# 🎓 StudyForge AI

### Multi-LLM Student Super Assistant

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=flat-square&logo=python)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.x-FF4B4B?style=flat-square&logo=streamlit)](https://streamlit.io)
[![LangChain](https://img.shields.io/badge/LangChain-Latest-1C3C3C?style=flat-square)](https://langchain.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**StudyForge AI** is an all-in-one AI-powered productivity platform built for students and developers. Combining the power of multiple LLM providers with an intuitive Streamlit interface, it delivers intelligent assistance across learning, coding, research, and career preparation — all from a single dashboard.

[Features](#-core-features) · [Tech Stack](#-tech-stack) · [Setup](#-setup-instructions) · [Architecture](#-how-it-works) · [Roadmap](#-future-roadmap) · [Contributing](#-contributing)

---

</div>
## 📌 Live Demo

🔗 **Live Demo:** [study-forage-ai](https://study-forage-ai.streamlit.app/))

---

## 🚀 Key Highlights

| Feature | Description |
|---|---|
| 🔗 **Multi-LLM Support** | OpenAI, Gemini, Groq, HuggingFace, Anthropic |
| 🧠 **LangChain Architecture** | Modular, production-grade LLM orchestration |
| 🎯 **6-in-1 Platform** | Chatbot, ATS Checker, Coding, Research, Notes, Learning |
| ⚡ **Fast Interactive UI** | Built on Streamlit for real-time, responsive experience |
| 📊 **ATS Resume Analysis** | AI-powered resume scoring with actionable suggestions |
| 💬 **Persistent Memory** | Context-aware conversations with full chat history |

---

## 🧠 Core Features

### 💬 AI Chatbot — *Memory Enabled*
A multi-role intelligent assistant that remembers what you've said.

- Context-aware conversations powered by LangChain memory
- Role-based response modes (tutor, mentor, peer, expert)
- Full chat history tracking and export
- Switch LLM providers on the fly

### 📄 ATS Resume Checker
Stop guessing whether your resume will make it past the filters.

- Upload your resume as a PDF
- Paste any job description to compare against
- Receive an **ATS Score**, list of **missing keywords**, and **AI-generated improvement suggestions**

### 👨‍💻 Coding Assistant
Your on-demand programming tutor and problem-solver.

- Supports Python, JavaScript, Java, C++, and SQL
- Delivers optimized code solutions with step-by-step explanations
- Handles debugging, algorithm design, and concept explanations

### 🔬 Research Tool
AI-powered deep-dive research on any topic.

- Structured, detailed output on any subject
- Persistent research history across sessions
- Downloadable results for offline use

### 📝 AI Study Notes Generator
Transform any topic into clean, structured study notes instantly.

- Automatically organized sections with key concepts
- Three difficulty levels: **Beginner**, **Intermediate**, **Advanced**
- Ready to review or export

### 🎯 Learning Assistant
Master concepts at your own pace with adaptive explanations.

- Three explanation modes: **Simple**, **Balanced**, **Detailed**
- Great for building conceptual clarity from first principles
- Ask follow-up questions in the same context

---

## 🏗️ Tech Stack

### Core Framework
- **[Streamlit](https://streamlit.io)** — UI and frontend interface
- **[LangChain](https://langchain.com)** — LLM orchestration and memory management

### LLM Integrations
| Provider | Models |
|---|---|
| OpenAI | GPT-3.5, GPT-4 |
| Google | Gemini Pro |
| Anthropic | Claude 3 |
| Groq | LLaMA 3, Mixtral (fast inference) |
| HuggingFace | Open-source transformer models |

### Libraries & Dependencies
```
langchain          langchain-core       langchain-community
openai             google-generativeai  anthropic
groq               transformers         huggingface-hub
scikit-learn       numpy                python-dotenv
streamlit          pypdf
```

---

## 📂 Project Structure
```
StudyForge-AI/
│── app.py                      # Main Streamlit app
│── chatbot.py                  # Chatbot logic (memory + roles)
│── ats_checker.py              # ATS analysis interface
│── coding_assistant.py         # Coding help module
│── research_tool.py            # Research functionality
│── notes_generator.py          # Notes generation
│── learning_assistant.py       # Concept explanation module
│── chat_memory.json            # Stores chat history

│── utils/                      # Utility modules
│   │── __init__.py
│   │── ats_score.py            # ATS scoring logic
│   │── embeddings.py           # Embedding generation
│   │── pdf_parser.py           # Resume PDF parsing

│── requirements.txt            # Dependencies
│── README.md                   # Project documentation
```
---

## ⚙️ Setup Instructions

### Prerequisites
- Python 3.9 or higher
- API keys for at least one LLM provider (see Step 4)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/studyforge-ai.git
cd studyforge-ai
```

### 2️⃣ Create a Virtual Environment

```bash
# Create environment
python -m venv venv

# Activate — macOS/Linux
source venv/bin/activate

# Activate — Windows
venv\Scripts\activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Configure Environment Variables

Create a `.env` file in the project root:

```env
# Add keys only for the providers you want to use
OPENAI_API_KEY=your_openai_key_here
GOOGLE_API_KEY=your_google_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here
GROQ_API_KEY=your_groq_key_here
HUGGINGFACEHUB_API_TOKEN=your_hf_token_here
```

> **Note:** You don't need all keys. The app gracefully handles missing providers and shows only available options.

### 5️⃣ Launch the Application

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501` in your browser.

---

## 🔄 How It Works

```
User Input / File Upload
         │
         ▼
  Streamlit Interface
         │
         ▼
  LangChain Router ──► Selects appropriate LLM based on tool + user preference
         │
         ▼
  LLM Provider (OpenAI / Gemini / Groq / Claude / HuggingFace)
         │
         ▼
  Structured Response
         │
         ▼
  Display + Download Options
```

1. User selects a tool from the sidebar
2. Inputs a query or uploads a file (e.g., resume PDF)
3. LangChain routes the request to the appropriate LLM chain
4. The AI processes input and returns structured, formatted output
5. Results are displayed with optional download for offline use

---

## 📊 Why StudyForge AI Stands Out

- ✅ **Unified platform** — six powerful tools, one interface
- ✅ **Real-world architecture** — LangChain + multi-provider API integration
- ✅ **Production-relevant patterns** — memory management, structured outputs, modular design
- ✅ **Broad applicability** — covers Education 📚, Coding 👨‍💻, Career 💼, and Research 🔬
- ✅ **Developer-friendly** — clean project structure, easy to extend with new tools

---

## ⚠️ Known Limitations

- API rate limits may affect response speed under heavy use
- All LLM providers require valid API keys
- PDF parsing quality depends on document formatting
- No persistent user accounts or cross-session memory (yet)

---

## 🔮 Future Roadmap

- [ ] 📄 Advanced resume parsing with NLP entity extraction
- [ ] 🧠 RAG-based document Q&A (chat with your PDFs, notes, textbooks)
- [ ] 🎤 Voice assistant integration for hands-free interaction
- [ ] 📊 User analytics dashboard with usage history
- [ ] 🔐 Authentication and per-user session management
- [ ] 🌍 Multi-language support

---

## 🤝 Contributing

Contributions are welcome and appreciated!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: your feature description"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please follow existing code style and include a brief description of what your PR changes or adds.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Adarsh Bhagat**
🚀 Software Engineer | MERN Stack Developer | AI/ML Enthusiast

[![GitHub](https://img.shields.io/badge/GitHub-@piyushjaiswal-181717?style=flat-square&logo=github)](https://github.com/adarshbhagatjii)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/adarsh-bhagat-a36a39269/)

---

<div align="center">

**⭐ If this project helped you, give it a star on GitHub and share it with others!**

*Built with ❤️ to make AI-powered learning accessible to every student.*

</div>
