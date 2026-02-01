# Debate-Arena----A-multi-agent-debating-RAG-system


Multi-agent debate system using LangChain. Specialized agents research opposing viewpoints via RAG + live web search, debate with evidence, and synthesize balanced conclusions.

## ✨ Features
- 🔵 Pro / 🔴 Con / ⚪ Moderator agents with distinct goals
- Hybrid evidence: RAG on custom docs + Tavily web search
- 2-round structured debate (argument → rebuttal → synthesis)
- Full citations for every claim (`[RAG-1]`, `[WEB-3]`)

## ⚙️ Setup
```bash
pip install -r requirements.txt
echo -e "OPENAI_API_KEY=your_key\nTAVILY_API_KEY=your_key" > .env