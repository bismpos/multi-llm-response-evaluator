# Multi-LLM Response Evaluator

A Python-based Agentic AI workflow that compares responses from multiple LLM providers, ranks them through a blind LLM-as-a-judge process, and synthesizes a final improved answer from the strongest responses.

## Overview

This project sends the same evaluation question to multiple language models:

- OpenAI GPT-4o Mini
- Google Gemini 2.5 Flash Lite
- Llama 3.3 70B Versatile via Groq

The responses are anonymized before being sent to a judge model. The judge ranks the answers using structured JSON output. The top-ranked responses are then used in a final consensus/synthesis step to generate an improved answer.

## Agentic AI Patterns Used

- Multi-model orchestration
- Fan-out / fan-in workflow
- Blind LLM-as-a-judge evaluation
- Structured JSON output parsing
- Consensus / synthesis pattern

## Technologies

- Python
- OpenAI API
- Google Gemini API
- Groq API
- Jupyter Notebook
- python-dotenv

## Project Structure

```text
multi-llm-response-evaluator/
├── notebooks/
│   └── multi-llm-evaluator-demo.ipynb
├── src/
│   └── main.py
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

## Example Workflow

1. The same question is sent to three LLMs.
2. Their responses are anonymized.
3. A judge model ranks the anonymous answers.
4. The top responses are synthesized into one final improved answer.