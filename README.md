# KnowledgeGraph-RAG

**Which passage supports an answer?** I built a PDF search system with two paths into the same document collection. One looks for similar text. The other follows ideas shared across passages.

[![A path from multiple heads through attention to the encoder in the Transformer paper](.github/readme/thread.jpg)](https://dhruvj2k4.github.io/#pages)

**[Explore ten concepts](https://dhruvj2k4.github.io/#pages)** from *Attention Is All You Need*. Choose a node to follow the connections behind a claim and check the paper. Then [remove a passage](https://dhruvj2k4.github.io/work/ai-systems/#bridge) to see how much of the explanation survives.

I curated the examples in the interactive map. In the PDF search system, FAISS retrieves passages by meaning and Neo4j looks up related entities. Both indexes retain chunk IDs so the agent can point back to the page.

[Trace a worked example](https://dhruvj2k4.github.io/work/ai-systems/) · [Search tools](KG_RAG_backend/modules/tools.py) · [Answer synthesis](KG_RAG_backend/modules/agent.py)

## Follow a question through the system

[![A worked retrieval path through a research paper](.github/readme/retrieval.svg)](https://dhruvj2k4.github.io/work/ai-systems/)

1. **Index** · Extract text, split it into chunks and retain document metadata.
2. **Retrieve** · Search by embedding similarity and follow shared entities in Neo4j.
3. **Synthesize** · Supply the two sets of results to the model and ask for a grounded answer.
4. **Review** · Check cited passages against the original PDFs. The portfolio example uses curated paths through a paper.

<details>
<summary>Open the app screenshot and architecture diagram</summary>

![Document list and chat UI with sample filenames](.github/readme/app.jpg)

![PDF chunking, entity extraction and retrieval](.github/readme/how.svg)

</details>

| Read first | What's in it |
|---|---|
| [`modules/agent.py`](KG_RAG_backend/modules/agent.py) | Runs both searches and writes the one answer |
| [`modules/tools.py`](KG_RAG_backend/modules/tools.py) | The two searches |
| [`modules/KnowledgeGraph.py`](KG_RAG_backend/modules/KnowledgeGraph.py) | Builds the graph in Neo4j |

## Run it

> [!WARNING]
> Use a **dedicated, empty Neo4j database**. Rebuilding the graph clears the database across users. Run this as a single-user prototype with documents you have permission to process.


You need Python 3.11, Node, Docker, a [Neo4j](https://neo4j.com/product/auradb/) database and a [Together AI](https://www.together.ai/) key.

```bash
git clone https://github.com/DhruvJ2k4/KnowledgeGraph-RAG.git
cd KnowledgeGraph-RAG
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cd KG_RAG_backend
docker compose up -d postgres      # holds the user accounts
cp .env.example .env               # set Postgres, JWT, Together and NEO4J_URI, NEO4J_USERNAME, NEO4J_PASSWORD
uvicorn main:app --port 8000
```

In a second terminal:

```bash
cd frontend
npm ci --legacy-peer-deps
npm run dev
```

| Do this | You should see |
|---|---|
| Open `localhost:8000/health` | `{"status":"ok"}` |
| Open the address Vite prints, and register | The screen above, with no files |
| Upload two short PDFs, then open **Knowledge Graph** and build it | Each file marked "Graph Built" |
| Ask something both files touch on | One answer, ending with the documents and pages it used |

## Evaluating the graph

The Visualization tab contains a fixed illustration. Inspect the generated graph in Neo4j. Use text-based PDFs for extraction.

A useful comparison would hold the corpus and questions constant, identify the supporting pages in advance and measure how often vector search alone and hybrid search return those pages. This repository makes no measured retrieval advantage claim.

MIT licence, see [LICENSE](LICENSE).
