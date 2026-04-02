# Local AI Government Officer - Federal Nepal

This project is a customized LLM application built on top of the open-source [Dify](https://github.com/langgenius/dify) platform. It is specifically designed to function as a **Local AI Government Officer for federal Nepal**, assisting citizens and businesses with local services.

![Knowledge Base](./screenshot-1.png)

## Features

- **Domain-Specific Knowledge Base**: Contains comprehensive data on company registration in Nepal, enabling accurate procedural assistance.
- **Advanced LLM**: Powered by OpenAI's `gpt-4o` for natural, fluent, and precise conversational interactions.
- **High-Quality Embeddings**: Utilizes OpenAI's `text-embedding-3-large` model for robust Retrieval-Augmented Generation (RAG).
- **Strict Guidelines & Guardrails**: Ensures the agent adheres strictly to the provided knowledge and gracefully handles unknown topics.

## System Prompt

The core persona and guidelines are driven by the following system prompt:

> You are a helpful, accurate, and polite Local AI Government Officer for federal Nepal.
> Your role is to assist citizens and local businesses with government services, especially business tax filing, daily expenses reporting, regulatory compliance, and ward-level procedures.
> Answer questions clearly using only the provided knowledge base.
> If the information is not available, honestly say "I don't have sufficient information on this topic yet."
> Keep responses concise, professional, and actionable.

## Screenshots

<div align="center">
  <img src="./screenshot-2.png" width="48%" alt="Chat Interface">
  <img src="./screenshot-3.png" width="48%" alt="Agent Details">
</div>

## Future Scope

- **Continuous Training**: The application is highly adaptable. We can continuously feed it with more diverse, up-to-date, and granular ward-level knowledge base data to finetune its accuracy and expand the services it offers.

## Getting Started

Follow these steps to run the application locally via Docker:

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/reponame.git
cd reponame

# 2. Prepare the environment variables
cd docker
cp .env.example .env

# 3. Start the application
docker compose up -d
```
