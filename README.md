# Simple Chatbot 🤖

A simple AI-powered chatbot built using **LangGraph, LangChain, OpenAI, and Streamlit**. This project demonstrates how to build a conversational AI application with a separate backend workflow and frontend interface.

## 📁 Project Structure

```text
SIMPLE-CHATBOT/
│
├── .gitignore
├── .env
├── langgraph_backend.py
├── streamlit_frontend.py
├── requirements.txt
└── README.md
```

**Project Components:**

- `langgraph_backend.py` – Handles the chatbot's backend logic, LLM integration, graph workflow, and checkpointing.
- `streamlit_frontend.py` – Provides the interactive chatbot interface using Streamlit.
- `requirements.txt` – Contains the required Python dependencies.
- `.env` – Stores environment variables, including the OpenAI API key.
- `.gitignore` – Prevents sensitive and unnecessary files from being uploaded to GitHub.

## ✨ Features

- Interactive chatbot interface using Streamlit.
- OpenAI LLM integration using LangChain.
- Graph-based workflow management using LangGraph.
- Message handling using LangGraph's `add_messages` reducer.
- Conversation state management.
- In-memory checkpointing using `InMemorySaver`.
- Thread-based conversation management using `thread_id`.
- Secure API key management using environment variables.

## 🛠️ Technologies Used

- Python
- LangGraph
- LangChain
- LangChain OpenAI
- OpenAI API
- Streamlit
- Python Dotenv

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

Navigate to the project directory:

```bash
cd SIMPLE-CHATBOT
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

Install all required packages:

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory of the project.

Add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Replace `your_openai_api_key_here` with your actual OpenAI API key.

**Important:** Never upload your actual `.env` file or API key to GitHub.

### 5. Run the Application

Start the Streamlit application:

```bash
streamlit run streamlit_frontend.py
```

The application will open in your browser, usually at:

```text
http://localhost:8501
```

## 🧠 How It Works

The project is divided into two main components.

### Backend – LangGraph

The backend uses LangGraph to create and manage the chatbot workflow.

The workflow consists of:

1. **ChatState:** Defines the chatbot's state using `TypedDict`.
2. **Chat Node:** Receives conversation messages and sends them to the OpenAI model.
3. **Message Reducer:** Uses `add_messages` to manage messages in the graph state.
4. **Checkpointer:** Uses `InMemorySaver` to save conversation checkpoints.
5. **Graph Compilation:** Compiles the workflow into an executable chatbot.

**Workflow Architecture:**

```text
       START
         |
         v
     Chat Node
         |
         v
        END
```

### Frontend – Streamlit

The frontend provides the user interface.

It uses:

- `st.chat_input()` to receive user messages.
- `st.chat_message()` to display user and AI messages.
- `st.session_state` to maintain the displayed message history during the Streamlit session.
- `chatbot.invoke()` to send messages to the LangGraph backend.

### Conversation Management

The chatbot uses a thread ID to identify its conversation:

```python
CONFIG = {
    "configurable": {
        "thread_id": "thread-1"
    }
}
```

The thread ID allows LangGraph to associate saved checkpoints with a particular conversation.

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | Your OpenAI API key |

## ⚠️ Limitations

- `InMemorySaver` stores checkpoints in memory. Checkpoint data is lost when the application process stops.
- Streamlit session state is not permanent database storage.
- The current implementation uses a fixed thread ID.
- The project is intended for learning and experimentation, not production deployment.

## 🚀 Future Improvements

- Support multiple independent user conversations.
- Add persistent conversation storage using PostgreSQL or SQLite.
- Implement conversation history management.
- Add user authentication.
- Improve error handling and API response management.
- Deploy the chatbot online.

## 👨‍💻 Author

**Waheed**

Software Engineering Student | AI & Machine Learning Enthusiast

---

⭐ If you find this project useful, consider giving the repository a star!