# Prabhjot Singh — Developer Portfolio ✨

**My interactive portfolio, with an AI chatbot that answers questions about my experience and projects.**

🔗 **Live:** https://prabhjotsinghrainu.vercel.app

## Highlights

- 🤖 **AI chatbot:** ask about my skills, projects and experience; answers come from my CV using RAG (LangChain + FAISS + Google Gemini)
- 🐙 **Live GitHub activity** pulled from the GitHub API
- 🖥️ Built-in terminal, achievements, a hidden Snake game and other interactive touches
- 🎨 WebGL backgrounds, particles, custom cursor, sound effects and smooth animations
- 📱 Responsive and installable as a PWA

## Tech stack

| Part | Tech |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Motion, OGL (WebGL), Typed.js |
| Backend | Python, FastAPI, LangChain, FAISS, Google Gemini, pypdf |

## Project structure

```
src/        # React app: sections, components, effects
backend/    # FastAPI: /api/chat (RAG over my CV) and /api/github
pwa/        # service worker template
```

## Getting started

```bash
git clone https://github.com/pr7bh/Portfolio.git
cd Portfolio
npm install
npm run dev     # frontend at http://localhost:5173

cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload   # needs a Gemini API key in .env
```

---

Let's connect on [LinkedIn](https://www.linkedin.com/in/pr7bh/).
