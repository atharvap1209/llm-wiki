# LLM Wiki

A personal knowledge base pattern where an LLM incrementally builds and maintains a structured wiki from your raw sources — instead of re-deriving answers from scratch on every query.

Inspired by [Andrej Karpathy's LLM Knowledge Bases idea](https://gist.github.com/karpathy/442a6c5d6f449f2f9e1f1db2a42e7de9).

---

## The Core Idea

Most RAG systems re-derive knowledge on every query. This is different.

When you add a source, the LLM reads it, extracts what matters, and integrates it into a persistent wiki — updating concept pages, filing interview stories, noting where new data contradicts old claims. The synthesis is done once and kept current, not recomputed every time.

The wiki compounds. Cross-references are already there. Contradictions have already been flagged. Every new source makes every previous article richer.

**The three layers:**
- `resources/` — your raw sources (PDFs, markdown files, articles). Immutable. LLM reads, never writes.
- `wiki/` — LLM-generated markdown articles. Compiled summaries, concept pages, story banks, connection articles. LLM owns this entirely.
- `.claude/CLAUDE.md` — the schema. Tells the LLM who you are, how the wiki is structured, and what workflows to follow. This is what makes it personal.

---

## My Build: AI PM Interview Prep

I built this for a specific domain: preparing for AI Product Manager interviews.

**The problem:** AI PM interview prep involves synthesizing research papers, company teardowns, personal project case studies, and behavioral frameworks — across 20+ sources. A generic RAG system has no idea which SPARC story to recommend when asked about stakeholder management, or which failure mode is most relevant to a specific company's architecture.

**What I built:** A wiki of 19 compiled articles across four categories:
- `wiki/concepts/` — RAG, chunking, evals, agentic design, LLM fundamentals, RAGAS metrics, onboarding design
- `wiki/companies/` — Glean, Notion AI, Salesforce Agentforce (architecture + PM teardowns)
- `wiki/interview-answers/` — STAR stories, product sense framework, behavioral question bank
- `wiki/connections/` — Cross-article synthesis (e.g. RAG failure modes × eval design)

**Sources compiled:** 17 vault files + 7 research PDFs (RAGAS paper, Lost in the Middle, Anyscale RAG guide, Hamel's Evals blog, Wispr Flow teardown, Salesforce pricing analysis)

**The interface:** Claude Code on one side, Obsidian on the other. LLM edits wiki files; I browse the results in real time.

---

## What Makes This Different from RAG

| Standard RAG | This pattern |
|---|---|
| Re-derives answers from raw sources every query | Answers from compiled, pre-synthesized articles |
| No accumulated understanding | Knowledge compounds with every new source |
| Treats all users identically | Schema layer makes it personal to your context |
| Chunks and retrieves fragments | Retrieves whole structured articles with cross-references |
| Hard to audit what the system "knows" | Wiki is readable — you can see exactly what's compiled |

---

## Directory Structure

```
llm-wiki/
├── .claude/
│   └── CLAUDE.md          # Schema: who you are, wiki conventions, workflows
├── resources/             # Raw sources (your PDFs, markdown files)
├── wiki/
│   ├── _index.md          # Master index — LLM reads this first on every query
│   ├── concepts/          # Concept articles (RAG, evals, chunking, etc.)
│   ├── companies/         # Company teardowns
│   ├── interview-answers/ # STAR stories, frameworks
│   └── connections/       # Cross-article synthesis
└── README.md
```

---

## How to Use This

### 1. Fork and configure the schema
Edit `.claude/CLAUDE.md` with your own context: who you are, what domain you're building for, what categories make sense for your wiki.

### 2. Drop sources into `resources/`
Any format Claude Code can read: markdown files, PDFs (requires Poppler for PDF text extraction), plain text.

### 3. Tell the LLM to compile
Open Claude Code in the wiki directory and say: **"compile"**

The LLM reads each source, extracts key information, and writes structured wiki articles. It updates `wiki/_index.md` automatically.

### 4. Query
Ask questions directly: *"How do I answer a question about AI guardrails?"* or *"What do I know about Glean's architecture?"*

The LLM reads `_index.md` first, pulls relevant articles, synthesizes an answer grounded in your wiki.

### 5. Lint periodically
Ask: *"lint the wiki"* — the LLM checks for orphan pages, missing cross-references, stale content, and gaps worth filling.

---

## The Schema Layer (`.claude/CLAUDE.md`)

This is the most important file. It tells the LLM:
- Who you are and what domain this wiki serves
- What categories the wiki uses and what belongs in each
- Naming conventions, article format, cross-reference style
- How to handle contradictions between sources

See `.claude/CLAUDE.md` in this repo for an example schema (sanitized).

---

## Stack

- **LLM:** Claude Code (claude-sonnet-4-6) via Anthropic
- **Wiki viewer:** Obsidian (graph view + wikilinks)
- **PDF extraction:** Poppler (pdftotext)
- **Storage:** Local markdown files — no database, no embeddings, no vector store
- **Version control:** Git

No RAG infrastructure. No embeddings. No vector DB. At the scale of hundreds of articles, an index file is enough.

---

## Example Wiki Article

See `wiki/concepts/example-concept.md` for a sanitized example of what a compiled concept article looks like.

---

## Key Insight

> The schema layer is where this becomes personal. The same question returns different answers for different users because the wiki knows your specific context — your projects, your stories, your gaps. That's what generic RAG can't replicate.

---

## Related

- [Andrej Karpathy's original tweet](https://x.com/karpathy) on LLM knowledge bases
- [Karpathy's idea file (gist)](https://gist.github.com/karpathy/442a6c5d6f449f2f9e1f1db2a42e7de9)
- Vannevar Bush's Memex (1945) — the original vision for personal associative knowledge stores
