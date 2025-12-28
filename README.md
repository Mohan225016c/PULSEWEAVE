# PulseWeave: System Walkthrough & Architecture

## System Overview
**PulseWeave** is a real-time agentic intelligence system designed to continuously monitor information streams, perform cognitive reasoning, and buffer context in a lightweight memory store before streaming insights to an analyst terminal.

Unlike traditional Chatbots (Request-Response), **PulseWeave** runs on a **Clocked Agent Loop**:
1.  **Collector**: Ingests raw data (RSS/Streams).
2.  **Memory**: Deduplicates and stores raw events.
3.  **Analyzer**: Polls memory, reasons on new events, and generates insights.
4.  **Dispatcher**: Push-notifies the frontend via SSE.

## 🏗️ Architecture Design

```mermaid
graph TD
    Data[External Data Streams] -->|Poll/Push| Collector[Event Collector Agent]
    Collector -->|Raw Events| Memory[(SQLite Cognitive Buffer)]
    
    subgraph Agent Loop
        Analyzer[Reasoning Agent] -->|Poll Unprocessed| Memory
        Analyzer -->|LLM Reasoning| Analyzer
        Analyzer -->|Insights| Memory
    end
    
    Analyzer -->|Real-time Push| Dispatcher[SSE Dispatcher]
    Dispatcher -->|Stream| Frontend[Analyst Terminal]
    
    style Memory fill:#f9f,stroke:#333
    style Analyzer fill:#ccf,stroke:#333
```

### Why this fits "Post-Transformer AI"
-   **Continuous vs Discrete**: Transformers are static functions (Input -> Output). PulseWeave wraps the LLM in a stateful loop, giving it "time" to think and "memory" to evolve.
-   **Active vs Passive**: The system doesn't wait for a user prompt. It actively scans the environment.
-   **System 2 Thinking**: The "Reasoning Trace" step simulates a deliberate thought process before outputting a summary, mimicking cognitive deliberation.

## 📂 Folder Structure
The project is organized to separate concerns strictly between the agent brain (backend) and the visual cortex (frontend).

```
PulseWeave/
├── backend/
│   ├── main.py              # FastAPI entry point & Orchestrator
│   ├── models.py            # Pydantic Data Contracts (Event, Insight)
│   ├── agents/
│   │   ├── collector.py     # Data Ingestion & Fallback Logic
│   │   ├── analyzer.py      # Cognitive Engine (Mock/Real LLM)
│   │   ├── memory.py        # SQLite Interface (Short-term context)
│   │   └── dispatcher.py    # SSE Broadcasting System
│   └── __init__.py
├── frontend/
│   ├── index.html           # Analyst Terminal Structure
│   ├── css/style.css        # "High-Stakes" Terminal Styling
│   └── js/app.js            # SSE Client & Dynamic DOM
├── validate_system.py       # Automated Verification Script
└── requirements.txt         # Dependencies
```

## ✅ Verification Results
The system was validated using an automated script (`validate_system.py`) which confirmed:
1.  **Server Boot**: FastAPI starts successfully.
2.  **Health Check**: `/health` endpoint returns `{"status": "active"}`.
3.  **Data Flow**: SSE connection established and initial handshake received.

## 🚀 How to Run
1.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
2.  **Start the Agent System**:
    ```bash
    uvicorn backend.main:app --reload
    ```
3.  **Access the Terminal**:
    Open `http://127.0.0.1:8000` in your browser.

## 🔧 Configuration
-   **Data Sources**: Edit `RSS_FEEDS` list in `backend/agents/collector.py`.
-   **LLM Integration**: Replace the mock logic in `backend/agents/analyzer.py` with actual API calls (e.g., OpenAI/Gemini) for production use.
