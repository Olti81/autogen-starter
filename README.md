# Autogen Starter

A minimal, Dockerized starting point for [AutoGen](https://github.com/microsoft/autogen) multi-agent conversations: an `AssistantAgent` paired with a `UserProxyAgent` that can execute code and reports back until the task is marked complete.

## Setup

1. Copy `.env.example` to `.env` and set your `OPENAI_API_KEY`.
2. Edit the `task` string at the bottom of `app.py` to describe what you want the assistant to do.

## Run locally

```bash
pip install -r requirements.txt
python app.py
```

## Run with Docker

```bash
docker compose up --build
```

The user proxy agent executes any code the assistant writes inside the `webpage1/` working directory (gitignored).
