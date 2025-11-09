# 🔍 Deep Research – Autonomous Research Agent

This repository hosts an **AI-powered research system** that conducts deep, multi-step investigation on any topic.  
It uses **agentic reasoning**, **async information retrieval**, and **structured report generation** to produce high-quality insights — not just summaries.

The web interface is built with **Gradio**, allowing you to run research tasks directly in your browser.

---

## 🚀 Features

- ✅ Multi-step autonomous research
- ✅ Breaks large queries into sub-topics automatically
- ✅ Uses search + reasoning + structured synthesis
- ✅ Outputs **clear research reports** in Markdown
- ✅ Web-based interface built with **Gradio**
- ✅ Simple and extensible agent architecture

---

## 🧱 Project Structure
deep_research/
├── deep_research.py # Main UI entrypoint (Gradio)
├── research_manager.py # Coordinates all research steps
├── planner_agent.py # Breaks query into research tasks
├── search_agent.py # Gathers information from the web
├── writer_agent.py # Synthesizes readable research reports
├── email_agent.py # (Optional) Sends reports via email
├── .env.example # Example environment variable file
├── requirements.txt # Python dependencies
└── README.md # Project documentation