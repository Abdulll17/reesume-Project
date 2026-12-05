# ResumeLens — Running Website

A local ResumeLens ATS resume analyzer with a FastAPI backend and Claude API integration.

## 1. Install Python

Install Python 3.10 or newer from https://www.python.org/downloads/.
During installation on Windows, enable **Add Python to PATH**.

## 2. Open this folder in a terminal

In File Explorer, open the `resumelens_website` folder, click the address bar, type `cmd`, and press Enter.

## 3. Create a virtual environment

```bat
py -m venv venv
venv\Scripts\activate
```

If `py` does not work, try `python` instead.

## 4. Install packages

```bat
python -m pip install -r requirements.txt
```

## 5. Add your Claude API key

1. Open the Anthropic Console: https://console.anthropic.com/
2. Create an API key and ensure your account has API access/credits.
3. In this project folder, make a copy of `.env.example` and name the copy `.env`.
4. Open `.env` and replace `your_anthropic_api_key_here` with your actual key.
5. Do not share `.env`, upload it publicly, or paste the key into `index.html`.

The `.env` file should look like:

```env
ANTHROPIC_API_KEY=sk-ant-your-real-key
CLAUDE_MODEL=claude-sonnet-4-5-20250929
```

If that model is not available to your account, set `CLAUDE_MODEL` to a model ID enabled for your Anthropic account.

## 6. Start the website

```bat
uvicorn app:app --reload
```

You should see a message that the server is running at `http://127.0.0.1:8000`.

Open this address in Chrome or Edge:
http://127.0.0.1:8000

Keep the terminal window open while using the website. Press `Ctrl + C` in the terminal to stop it.

## Features

- Upload a text-based PDF resume (up to 5 MB) or paste resume text.
- Paste a job description and optionally specify a target role.
- Get ATS score, category scores, matched/missing keywords, red flags and up to three bullet rewrites.
- Download a Markdown analysis report.
- API key stays on the Python backend and is not sent to the browser.

## Notes and troubleshooting

- AI analysis requires an active Anthropic API key and API billing/credits. The website interface itself can start without a key, but analysis will return a setup message.
- The PDF text extraction library is loaded from a CDN, so PDF upload needs an internet connection. If it does not load, paste the resume text instead.
- Scanned/image-only PDFs may not contain selectable text. Use a text-based PDF or paste the resume text.
- ResumeLens provides an AI-generated estimate, not a guarantee of ATS performance or an employment outcome.
- This project is configured for local development. To publish it publicly, deploy the FastAPI app to a hosting provider and configure `ANTHROPIC_API_KEY` as a server-side environment variable. Never commit `.env` to GitHub.
