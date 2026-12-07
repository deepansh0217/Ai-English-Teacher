ZeroToFluent

An AI English teacher that takes learners from the alphabet to confident conversation, one small lesson at a time.

Features
Guided lessons based on a 9-stage learning workflow
Chat with an AI teacher that corrects mistakes kindly
Vocabulary and tenses tests with AI-generated questions
Saved conversations and progress for every learner
Tech stack

Flask, LangGraph, LangChain, Groq, SQLite, HTML/CSS/JavaScript

## Keep chats and accounts on Render

The app stores accounts, progress, conversations, and LangGraph chat history in
`english_teacher.db`. Render's normal service filesystem is temporary, so the
database is lost on a restart or deploy unless the service has a persistent
disk.

In the Render service settings, attach a persistent disk mounted at
`/var/data`, then add this environment variable:

```text
DATA_DIR=/var/data
```

Both the account database and LangGraph checkpointer use this directory. Keep
the disk attached across deploys; existing databases in the old temporary
filesystem cannot be recovered after Render has discarded them.

Project structure
├── server.py          # Flask API + serves the frontend
├── database.py        # SQLite users, conversations, progress, tests
├── lessons.py         # Lesson content
├── teacher_graph.py   # LangGraph teacher and quiz generator
├── requirements.txt
└── static/
    ├── index.html
    ├── style.css
    └── script.js
