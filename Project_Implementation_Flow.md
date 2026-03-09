# Project Implementation Flow: Deep Dive

This document provides a comprehensive, step-by-step implementation guide for both the RAG-based Marketing Intelligence Assistant and the Multi-Agent Marketing Optimization System.

---

## 1. Project 1: RAG-Based Marketing Intelligence Assistant

### Step 1: Data Architecture & Ingestion
- **Structured Data**: Ingest website analytics (CSV) using `pandas`. Focus on cleaning nulls in 'conversions' and 'revenue' columns.
- **Unstructured Data**: Use `LangChain` loaders (e.g., `PyPDFLoader`, `UnstructuredHTMLLoader`) to process marketing whitepapers, campaign strategy PDFs, and SEO reports.
- **Chunking Strategy**: Apply `RecursiveCharacterTextSplitter` with `chunk_size=1000` and `chunk_overlap=100`. This ensures that context isn't lost at the boundaries of chunks.

### Step 2: Vector Embedding & Storage
- **Model Selection**: Use Azure OpenAI `text-embedding-3-small` for a balance between speed and performance.
- **Vector Database**: Initialize a `FAISS` index.
- **Indexing**: Convert each text chunk into a 1536-dimensional vector and store it along with metadata (source file name, page number, timestamp).

### Step 3: Retrieval Logic
- **Similarity Search**: Implement `vectorstore.similarity_search_with_score(query, k=5)`.
- **Reranking (Optional but Recommended)**: Use a Cross-Encoder model to rerank the top 5 results to ensure the most relevant context is at the top.
- **Context Assembly**: Concatenate the retrieved text chunks into a single "Context" block for the LLM.

### Step 4: Prompt Engineering & Generation
- **System Prompt**: 
  > "You are a Marketing Intelligence Assistant. Use ONLY the provided context to answer. If the answer is not in the context, say 'I do not have enough information.' Cite your sources using [Source: Filename]."
- **LLM Selection**: Use `gpt-4o` on Azure OpenAI for its superior reasoning over marketing data charts.

### Step 5: Evaluation & Feedback
- **Grounding Check**: Tag responses where the LLM uses external knowledge instead of provided context.
- **User Feedback Loop**: Implement a simple Thumb-Up/Down UI to collect real-world performance data.

---

## 2. Project 2: Multi-Agent Marketing Optimization System

### Step 1: Framework Setup
- **Orchestrator**: Use `AutoGen` or `LangGraph` to manage the state and transitions between agents.
- **Agent Definitions**:
  - **Data Analyst Agent**: Specialized in `pandas` and `numpy` for trend analysis.
  - **Forecaster Agent**: Specialized in time-series modeling (Prophet).
  - **Strategic Optimizer Agent**: Uses LLM reasoning to suggest budget Shifts.
  - **Executive Reporter Agent**: Summarizes technical findings into business-friendly language.

### Step 2: Tool Development (Function Calling)
- Create a `tools.py` module containing:
  - `get_campaign_performance(campaign_id)`: Fetches data from CSV.
  - `run_forecast_model(data)`: Returns predicted ROI for the next 30 days.
  - `generate_powerbi_link(report_id)`: Generates a view link for the user.

### Step 3: Conversation Design (Orchestration)
- **Sequence**:
  1. User asks "Why did my ROI drop in Summer Sale?"
  2. **Manager** assigns task to **Analyst**.
  3. **Analyst** calls `get_campaign_performance`, detects a drop in Click-Through Rate (CTR).
  4. **Forecaster** predicts if the drop will continue.
  5. **Optimizer** suggests a 20% budget shift to "Spring Refresh".
  6. **Reporter** compiles the final answer.

### Step 4: Handling Edge Cases
- **Loop Prevention**: If agents keep arguing about a budget shift, the Orchestrator forces a termination after 5 turns.
- **Incomplete Tools**: If a tool returns an error, the agent is prompted to "self-correct" and try a different parameter.

### Step 5: Integration
- Wrap the entire workflow in a `FastAPI` endpoint that accepts a query and returns the final agentic response along with the "thought trace".
