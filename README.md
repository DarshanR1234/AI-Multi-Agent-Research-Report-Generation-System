# AI Multi-Agent Research & Report Generation System

## Overview

AI Multi-Agent Research & Report Generation System is an Agentic AI project built using LangChain, Groq LLMs, and Tavily Search.

The system automatically:

1. Searches the web for recent information.
2. Reads and extracts content from relevant webpages.
3. Generates a structured research report.
4. Reviews the report and provides feedback.

This project demonstrates how multiple AI agents can collaborate to perform research-oriented tasks.

---

## Features

* Web search using Tavily API
* Webpage scraping using BeautifulSoup
* Research report generation
* Automated report review and scoring
* Multi-agent workflow
* Groq-powered LLM inference
* Modular and extensible architecture

---

## Project Architecture

```text
User Topic
     ↓
Search Agent
     ↓
Web Search Tool (Tavily)
     ↓
Reader Agent
     ↓
URL Scraping Tool
     ↓
Writer Chain
     ↓
Research Report
     ↓
Critic Chain
     ↓
Feedback & Score
```

---

## Tech Stack

* Python
* LangChain
* Groq
* Tavily Search API
* BeautifulSoup
* Requests
* dotenv

---

## Project Structure

```text
project/
│
├── agents.py          # Agents and chains
├── tools.py           # Search and scraping tools
├── main.py            # Research pipeline
├── .env               # API keys
├── requirements.txt
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

---

## Run the Project

```bash
python main.py
```

Example:

```text
Enter a research topic:
Agentic AI
```

The system will:

* Search the web
* Read relevant content
* Generate a report
* Review the report

---

## Example Workflow

```text
Topic:
Agentic AI

Step 1:
Search Agent finds relevant sources

Step 2:
Reader Agent scrapes webpage content

Step 3:
Writer Chain creates research report

Step 4:
Critic Chain evaluates report quality
```

---

## Future Improvements

* LangGraph Integration
* Multi-URL Reading
* PDF Export
* Streamlit Interface
* Report Refinement Loop
* Memory and Conversation History
* RAG Integration with Vector Database

---

## Learning Outcomes

This project demonstrates:

* Agentic AI concepts
* Tool calling
* Multi-agent workflows
* LangChain agents
* Prompt engineering
* Web search integration
* Content extraction and summarization

---

## Author

Darshan Repale

AI/ML Engineer | Generative AI | LLM Applications | Flask | MongoDB | Agentic AI
