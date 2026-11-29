# 🤖 Digital Twin AI Agent

An intelligent, AI-powered personal assistant that acts as a digital representation of an individual. Built using **Google Gemini, LangChain, Retrieval-Augmented Generation (RAG), ChromaDB, and FastAPI**, this project enables users to interact with a personal AI assistant that understands their professional background, skills, education, projects, and experience.

The Digital Twin retrieves relevant information from personal documents and generates contextual responses using Google's Gemini models. It also integrates additional tools for mathematical calculations and external web searches.

## ✨ Key Features

- **AI-Powered Digital Twin:** A personalized AI assistant powered by Google Gemini.
- **Resume-Based Question Answering:** Answers questions about technical skills, education, projects, experience, and achievements.
- **Retrieval-Augmented Generation (RAG):** Retrieves relevant information from uploaded PDF documents.
- **Vector Database:** Uses ChromaDB to store and retrieve document embeddings.
- **Gemini Embeddings:** Converts document chunks into vector representations.
- **Intelligent AI Agent:** Uses LangChain to coordinate the LLM and external tools.
- **Calculator Tool:** Performs mathematical calculations.
- **Web Search Tool:** Retrieves current external information.
- **FastAPI Backend:** Exposes REST API endpoints for application interaction.
- **Interactive Frontend:** Provides a user-friendly interface to communicate with the Digital Twin.
- **Session Management:** Maintains conversational context using session IDs.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini API | Large Language Model |
| LangChain | AI agent orchestration |
| Gemini Embeddings | Text embeddings |
| RAG | Context-based document retrieval |
| ChromaDB | Vector database |
| FastAPI | Backend REST API |
| Streamlit | Frontend interface |
| Pydantic | Data validation |
| PyPDF | PDF document processing |
| Python Dotenv | Environment variable management |

## 📂 Project Structure

```text
digital-twin-ai-agent/
│
├── agent.py
│   └── Creates and configures the LangChain AI agent
│
├── api.py
│   └── FastAPI backend and REST API endpoints
│
├── frontend.py
│   └── User interface for interacting with the Digital Twin
│
├── llm.py
│   └── Gemini LLM initialization and configuration
│
├── main.py
│   └── Main application entry point
│
├── qa.py
│   └── Question-answering functionality
│
├── rag.py
│   └── Resume ingestion and vector database creation
│
├── retriever.py
│   └── Retrieves relevant information from ChromaDB
│
├── tools.py
│   └── Calculator, resume retrieval and web search tools
│
├── test_gemini.py
│   └── Tests Gemini API connectivity
│
├── requirements.txt
│   └── Python dependencies
│
├── data/
│   └── Personal resume PDF (kept locally)
│
├── chroma_db/
│   └── Generated vector database (kept locally)
│
├── .env
│   └── API credentials (not committed)
│
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Mithilesh123-mlrit/digital-twin-ai-agent.git
```

Navigate to the project directory:

```bash
cd digital-twin-ai-agent
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root project directory.

Add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

If your web search tool uses Tavily, configure:

```env
TAVILY_API_KEY=your_tavily_api_key
```

Get your Gemini API key:

https://aistudio.google.com/apikey

### 5. Add Your Resume

Create a `data` folder and place your resume PDF inside it.

Example:

```text
data/
└── Resume1.pdf
```

Use the filename and document path expected by your ingestion code.

### 6. Generate the Vector Database

Run the RAG ingestion script:

```bash
python rag.py
```

This processes the resume, generates embeddings, and creates the ChromaDB vector database.

## ▶️ Running the Application

### 1. Start the FastAPI Backend

Run:

```bash
python -m uvicorn api:app --reload
```

The backend will be available at:

http://127.0.0.1:8000

### 2. Open API Documentation

FastAPI provides interactive Swagger documentation:

http://127.0.0.1:8000/docs

Use this interface to test the available API endpoints.

### 3. Start the Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run frontend.py
```

The Streamlit application will open in your browser.

Keep both the backend and frontend running while using the application.

## 🔗 API Endpoints

The FastAPI backend provides the following endpoints:

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API homepage |
| GET | `/health` | Server health check |
| POST | `/chat` | Send messages to the Digital Twin |
| DELETE | `/session/{session_id}` | Delete a conversation session |

### Example: Chat API

**POST `/chat`**

Request:

```json
{
  "message": "What are my technical skills?"
}
```

Example response:

```json
{
  "session_id": "generated-session-id",
  "response": "Your technical skills include..."
}
```

The session ID can be reused for subsequent messages to maintain conversation history.

## 🧠 System Architecture

```text
                 USER
                   |
                   v
            FRONTEND
             Streamlit
                   |
                   v
            FASTAPI SERVER
                   |
                   v
             LANGCHAIN AGENT
                   |
                   v
             GOOGLE GEMINI
                   |
          +--------+--------+
          |        |        |
          v        v        v
       RESUME   CALCULATOR  WEB
      RETRIEVAL    TOOL    SEARCH
          |
          v
       RETRIEVER
          |
          v
        CHROMADB
          |
          v
    RESUME DOCUMENTS
```

## 🔍 How Retrieval-Augmented Generation Works

1. The resume PDF is loaded from the data directory.
2. The document is split into smaller text chunks.
3. Gemini embeddings convert text chunks into vector representations.
4. ChromaDB stores the generated embeddings.
5. A user submits a question through the frontend.
6. The FastAPI backend forwards the request to the LangChain agent.
7. The retriever searches ChromaDB for relevant resume information.
8. Retrieved context is provided to the Gemini model.
9. Gemini generates a relevant response for the user.

## 🔐 Security

- Store API credentials in `.env`.
- Never upload API keys to GitHub.
- Keep `.venv/` out of version control.
- Keep personal resume documents private.
- Exclude generated ChromaDB files from public repositories.
- Configure appropriate CORS origins before production deployment.

## 🚀 Future Enhancements

- Cloud deployment of FastAPI and frontend.
- Persistent conversation history.
- User authentication and authorization.
- Support for multiple resumes and documents.
- Voice-based interaction.
- Enhanced conversational memory.
- Improved UI and user experience.

## 👨‍💻 Author

**Mithilesh**

GitHub: https://github.com/Mithilesh123-mlrit

## ⭐ Project

If you find this project interesting, consider giving the repository a star!

Built with Python, Google Gemini, LangChain, RAG, ChromaDB, and FastAPI.
