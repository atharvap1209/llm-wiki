# LLM Wiki — Schema

This file configures how the LLM builds and maintains the wiki. Edit it to match your domain, your context, and your conventions. This is what makes the wiki personal.

---

## About Me

[Replace with your own context]

Example:
- Role: AI Product Manager, 2.5 years experience
- Domain: Enterprise SaaS, AI-native products, RAG pipelines, agentic systems
- Current focus: Interview prep for AI PM roles at Series B+ companies
- Key projects: [list your proof points here]
- Target companies: [list here]

The more specific this section, the more personalized every query response becomes.

---

## Wiki Structure

```
wiki/
├── _index.md              # Master index — updated on every compile
├── concepts/              # Core concepts: frameworks, techniques, mental models
├── companies/             # Company teardowns: architecture, strategy, PM angles
├── interview-answers/     # STAR stories, frameworks, behavioral question banks
└── connections/           # Cross-article synthesis: two concepts combined
```

**concepts/** — Each article covers one concept. Structure: definition → key mechanics → PM angles → proof points → sources.

**companies/** — Each article covers one company. Structure: what they do → architecture → PM-relevant details → interview angles → sources.

**interview-answers/** — Each article is either a STAR story, a framework, or a structured question bank.

**connections/** — Each article synthesizes two existing wiki articles. Used for "how do these two things relate?" questions that come up in interviews.

---

## Compile Workflow

When the user says "compile":

1. Read every file in `resources/`
2. For each source: extract key information, identify which wiki articles it informs
3. Write or update wiki articles — one article per concept/company/story
4. Update `wiki/_index.md` with all current articles (path, one-line summary, category)
5. Do not modify source files

When compiling a new source that contradicts an existing wiki article: note the contradiction in the article, do not silently overwrite.

---

## Query Workflow

When the user asks a question:

1. Read `wiki/_index.md` to identify relevant articles
2. Read those articles in full
3. Synthesize an answer grounded in the wiki content
4. Cite which articles the answer draws from
5. If the answer is valuable enough to keep, offer to file it as a new wiki article

---

## Article Format

Every wiki article should have:
- A title (H1)
- A brief description of what the article covers (1-2 lines, plain text)
- Sections organized by: key concepts → PM angles → proof points → sources
- Wikilinks to related articles using `[[wiki/path/to/article.md]]` format
- A `## Sources` section listing raw source files the article draws from

---

## Index Format (`wiki/_index.md`)

```markdown
# Wiki Index
_Last compiled: YYYY-MM-DD_
_Articles: N | Sources compiled: N_

## [Category]
- [[wiki/path/article.md]] — **Article Title**: one-line summary of what's inside.
```

---

## Lint Workflow

When the user says "lint":

1. Check for orphan articles (no inbound wikilinks from any other article)
2. Check for articles mentioned in the index but missing from disk
3. Check for concepts mentioned in multiple articles that should have their own page
4. Check for articles that haven't been updated despite new sources being added
5. Suggest gaps: what topics are referenced but not yet compiled?

---

## Conventions

- Article filenames: lowercase, hyphenated (`rag-failure-modes.md`, not `RAG Failure Modes.md`)
- No personal data in article filenames (use generic names even for personal stories)
- Cross-references use full relative paths: `[[wiki/concepts/rag-fundamentals.md]]`
- Sources section at the bottom of every article — never omit
- Numbers make articles interview-ready: always include specific metrics, dates, and benchmarks when available
