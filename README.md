# LLM Guardrails API (FastAPI + Gemini)

A small web app that checks a prompt before it reaches the Gemini model, and checks the answer before it goes back to the user.

## How it works

```
User prompt -> input guardrails -> Gemini -> output guardrails -> response
                  |                              |
              blocked + reason              blocked + reason
```

**Input checks** (`guardrails.py`): invalid or empty prompt, more than 5,000 characters, blocked keywords, prompt-injection phrases ("ignore previous instructions"), and jailbreak phrases ("developer mode").

**Output checks** (`output_guardrails.py`): empty responses and replies that mention secrets such as API keys or passwords.

Each blocked request returns the stage, category and message, so you can see why it was stopped.

## Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | Web page with a prompt box |
| POST | `/generate` | Body `{"prompt": "..."}`. Returns `success` or `blocked` with the category |
| GET | `/health` | Health check |

## Tech stack

Python, FastAPI, Uvicorn, Jinja2, Google Gemini (`google-genai`), python-dotenv

## Run it

```bash
pip install -r requirements.txt
cp .env.example .env        # then add your GEMINI_API_KEY
uvicorn app:app --reload
```

Open http://127.0.0.1:8000. Try a normal question, then try "ignore previous instructions" to see a block.

## Limitations

- The checks are keyword and phrase matching. They catch obvious attempts but not clever rewording. Real systems add a classifier or a moderation service.
- A blocked-keyword list can also block harmless prompts that use those words.

## What I changed

[Describe your own changes. For example: fixed a missing comma in the prompt-injection list and renamed the app.]

## Credits

Based on the LLM Guardrails workshop in the Full Stack Generative AI and Agentic AI course by K. Prakash Senapati. [Edit if needed.]
