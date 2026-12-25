<p><img src=".github/readme/banner.svg" width="100%" alt="KnowledgeGraph-RAG, a moving web of ideas drawn out of the project's own code"></p>

Upload a few PDFs, ask a question, and get one answer with the document and page it came from. It searches in two ways at once: by meaning, and by which ideas the documents have in common.

[Run it](#run-it) &nbsp; [How it works](#how-it-works) &nbsp; [What it gets wrong](#what-it-cant-do-yet)

**July 2025: working prototype.** I repaired the install in December 2026.

<p><img src=".github/readme/app.jpg" width="100%" alt="The app with two PDFs uploaded on the left and a chat panel on the right"></p>

<p><sub>The real app, filled with made-up file names.</sub></p>

## How it works

Most tools that answer questions about documents cut the text into pieces and look for the pieces that sound most like your question. That misses links between pages that use different words for the same thing.

So this one also builds a graph. A language model reads every piece and lists the ideas in it. When two pieces mention the same idea, they're joined, even if they sit in different documents.

<p><img src=".github/readme/how.svg" width="100%" alt="PDFs are cut into chunks of 800 characters. Ideas in each are found by a language model. The best three chunks by meaning and the best three by shared idea go into one answer with the document and page"></p>

| Read first | What's in it |
|---|---|
| [`modules/agent.py`](KG_RAG_backend/modules/agent.py) | Runs both searches and writes the one answer |
| [`modules/tools.py`](KG_RAG_backend/modules/tools.py) | The two searches |
| [`modules/KnowledgeGraph.py`](KG_RAG_backend/modules/KnowledgeGraph.py) | Builds the graph in Neo4j |

## Run it

You need Python 3.11, Node, Docker, a [Neo4j](https://neo4j.com/product/auradb/) database and a [Together AI](https://www.together.ai/) key. Use an **empty** Neo4j database: building a graph wipes whatever is in it.

```bash
git clone https://github.com/DhruvJ2k4/KnowledgeGraph-RAG.git
cd KnowledgeGraph-RAG
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cd KG_RAG_backend
docker compose up -d postgres      # holds the user accounts
cp .env.example .env               # then add your Neo4j and Together details
uvicorn main:app --port 8000
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

| Do this | You should see |
|---|---|
| Open `localhost:8000/health` | `{"status":"ok"}` |
| Open the address Vite prints, and register | The screen above, with no files |
| Upload two short PDFs, then open **Knowledge Graph** and build it | Each file marked "Graph Built" |
| Ask something both files touch on | One answer, ending with the documents and pages it used |

Checked again in December 2026: the install, the server, accounts, and the web app. Not checked again: the last two rows, because they need live Neo4j and Together accounts.

## What it can't do yet

- **The Visualization tab shows a fixed example.** Your real graph is in Neo4j, but that tab doesn't draw it.
- Building a graph clears the whole Neo4j database, for every user. It's safe for one person and not for two.
- There are no accuracy numbers. I haven't measured whether the graph beats plain search on the same questions, and that is the first thing I'd want to know.
- Scanned PDFs without real text won't work, because there's no text recognition.

MIT licence, see [`LICENSE`](LICENSE).

---

More by dhruv: [squadwriter](https://github.com/DhruvJ2k4/squadwriter) remembers every version of a prompt, and [bot-conversation-lab](https://github.com/DhruvJ2k4/bot-conversation-lab) makes two bots talk and scores them.
