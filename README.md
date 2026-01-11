# pulse.ai

pulse.ai is a multimodal AI personal assistant that combines classical Machine Learning and Generative AI to build a system that can understand intent, track sentiment, remember conversations, retrieve real-time information, and interact using voice, text, and images.

The goal of this project is not to build a chatbot, but to design a real AI system with clear separation of concerns, explainable decisions, and practical engineering tradeoffs.

---

## Why pulse.ai?

Most AI assistants rely entirely on large language models.  
pulse.ai takes a different approach:

- Machine Learning handles **structure and control** (intent, sentiment, signals)
- Generative AI handles **language and reasoning**
- The system adapts responses based on user context and emotional trends
- Real-time data is used where accuracy matters

This project focuses on **how AI systems should be designed**, not just what they can generate.

---

## High-Level Architecture

pulse.ai is built using three main components:

- **Streamlit (Frontend)**
  - User interaction layer
  - Text and voice input
  - Displays responses, sentiment, and images

- **Django + SQLite (Core Backend)**
  - Conversation memory
  - User data
  - Sentiment and intent logs
  - Long-term system state

- **Flask (AI Services)**
  - Google Gemini integration
  - Real-time search
  - Speech processing
  - Image generation

Each component has a single responsibility and communicates via APIs.

---

## Project Status

This project is being built in a focused 3-day sprint.
The repository will evolve daily as new capabilities are added.

Current status:
- Project structure initialized
- Architecture finalized
