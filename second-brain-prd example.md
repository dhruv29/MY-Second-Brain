# Jeff's Second Brain

**Generated:** 2026-04-04
**Inspired by:** [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (structured, interlinked knowledge) + traditional RAG (bulk data search)
**Summary:** An AI-powered second brain that incrementally builds and maintains a structured personal wiki from Gmail, Slack, and web sources -- keeping knowledge organized, interlinked, and searchable through Obsidian. The LLM handles all the bookkeeping: ingesting sources into wiki pages, maintaining cross-references, curating memory, and surfacing what matters.

---

## Phase 1: Foundation (Memory Layer)

**What to build:** Set up the memory vault folder structure and core identity files that form the foundation of the entire system. Everything else builds on this.

**Dependencies:** None (first phase)
**Estimated complexity:** Low

### Key Files to Create

| File | Purpose |
|------|---------|
| `SecondBrain/Memory/SOUL.md` | Agent personality, behavioral rules, communication style, boundaries |
| `SecondBrain/Memory/USER.md` | Jeff's profile, account IDs, integration config, timezone (MST), preferences |
| `SecondBrain/Memory/MEMORY.md` | Key decisions, lessons learned, active projects, important facts (must stay concise -- loaded into every conversation) |
| `SecondBrain/Memory/HEARTBEAT.md` | Checklist of what the heartbeat should monitor |
| `SecondBrain/Memory/HABITS.md` | Daily pillars tracker (see Phase 6) |
| `SecondBrain/Memory/BOOTSTRAP.md` | First-run onboarding script (see below) |
| `SecondBrain/Memory/daily/` | Directory for daily logs (`YYYY-MM-DD.md`) |
| `SecondBrain/Memory/wiki/` | LLM-maintained wiki (see below) |
| `SecondBrain/Memory/wiki/index.md` | Content-oriented catalog of all wiki pages |
| `SecondBrain/Memory/wiki/log.md` | Append-only chronological record of all ingestions and wiki operations |
| `SecondBrain/Memory/wiki/projects/` | Project status pages (one per active project) |
| `SecondBrain/Memory/wiki/concepts/` | Concept/topic pages (AI techniques, tools, frameworks) |
| `SecondBrain/Memory/wiki/people/` | People pages (contacts, collaborators, key relationships) |
| `SecondBrain/Memory/wiki/decisions/` | Decision records (what was decided, why, context) |
| `SecondBrain/Memory/wiki/research/` | Research summaries (AI news, papers, articles) |
| `SecondBrain/Memory/sources/` | Raw source material (immutable -- LLM reads but never modifies) |
| `CLAUDE.md` | Project instructions file (see below) |

### Three-Layer Architecture (LLM Wiki Pattern)

Inspired by [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), the vault uses a three-layer architecture:

1. **Sources Layer** (`SecondBrain/Memory/sources/`): Immutable raw material -- saved articles, clipped web pages, email threads, meeting notes. The LLM reads these but never modifies them. Files are added via Obsidian Web Clipper, manual save, or integration ingestion.

2. **Wiki Layer** (`SecondBrain/Memory/wiki/`): LLM-generated and LLM-maintained structured markdown. The agent owns this entirely -- creating pages, updating cross-references, maintaining `index.md` and `log.md`. Each page has YAML frontmatter + interlinked content. A single source might touch 10-15 wiki pages during ingestion.

3. **Schema Layer** (`CLAUDE.md` + `SOUL.md`): Configuration defining wiki structure, conventions, ingestion workflows, and agent behavior. This is the "instruction manual" the LLM follows when maintaining the wiki.

**Why this works:** LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass. Jeff curates sources and asks questions; the LLM handles all the bookkeeping.

**Daily logs** (`SecondBrain/Memory/daily/`) sit alongside the wiki as the raw "short-term memory" -- items get promoted into wiki pages by the daily reflection (Phase 6).

### Memory Categories (from your answers)

Structure the vault with these focus areas:
- **Project status and progress** -- active projects, milestones, blockers
- **Research and learning notes** -- AI news, technical discoveries, reference material
- **Personal goals and habits** -- daily pillars, long-term objectives
- **Content ideas and drafts** -- blog posts, documentation, email drafts

### BOOTSTRAP.md (First-Run Onboarding)

BOOTSTRAP.md is a first-run onboarding script. On Jeff's very first Claude Code session, the SessionStart hook detects this file and injects it into context. It drives an interactive conversation asking one question at a time:
1. Confirm name, timezone (Mountain Standard), role
2. Communication style preferences (formal/casual, verbose/concise)
3. Integration accounts (Gmail address, Slack workspace, GitHub username)
4. Proactivity preferences (already answered: Assistant level)
5. What topics to draft replies for vs. skip

After onboarding completes, BOOTSTRAP.md deletes itself. If a session ends mid-onboarding, the file persists and picks up next time (track progress with a `## Completed Steps` section in the file).

### CLAUDE.md (Project Instructions)

Create `CLAUDE.md` at the repo root with:

```markdown
# Jeff's Second Brain

AI-powered personal knowledge system built with Claude Code, the Claude Agent SDK, and Obsidian.

## Key Paths
- Memory vault: `SecondBrain/Memory/`
- Wiki (LLM-maintained): `SecondBrain/Memory/wiki/`
- Wiki index: `SecondBrain/Memory/wiki/index.md`
- Wiki log: `SecondBrain/Memory/wiki/log.md`
- Sources (immutable): `SecondBrain/Memory/sources/`
- Daily logs: `SecondBrain/Memory/daily/`
- Hooks: `.claude/hooks/`
- Scripts: `.claude/scripts/`
- Integrations: `.claude/scripts/integrations/`
- Skills: `.claude/skills/`
- Data/state: `.claude/data/`
- Drafts: `SecondBrain/Memory/drafts/`

## Project Conventions
- PRD (`.agent/plans/second-brain-prd.md`) is the source of truth -- execute phase by phase
- Timezone: Mountain Standard (America/Denver)
- Proactivity level: Assistant (act on low-risk items, ask for high-risk)
- No secrets in the vault -- API keys live in `.env` only
- Daily logs use `- HH:MM bullet point` format
- Memory files use YAML frontmatter where applicable
- HABITS.md uses `- [ ]` / `- [x]` checkbox syntax

## Wiki Conventions (LLM Wiki Pattern)
- Sources in `sources/` are IMMUTABLE -- never edit, only add
- Wiki pages in `wiki/` are LLM-OWNED -- the agent creates, updates, and cross-links them
- Every wiki page uses YAML frontmatter: `title`, `created`, `updated`, `tags`, `related`
- Use `[[wiki-links]]` (Obsidian format) for cross-references between pages
- Every ingestion must update `wiki/index.md` and append to `wiki/log.md`
- Log format: `## [YYYY-MM-DD] <operation> | <title>` (parseable by Unix tools)
- Wiki operations: `ingest` (new source), `query` (filed answer), `lint` (maintenance pass), `reflect` (daily curation)
- One entity/concept per page -- prefer many small pages over few large ones
- When ingesting a source, update ALL relevant existing pages (people, projects, concepts) -- a single source may touch 10-15 pages

## Security Boundaries (NEVER without explicit permission)
- Send emails or messages on Jeff's behalf
- Post to social media
- Modify files outside the memory vault
- Access financial data or make purchases
- Delete anything

## Build Commands
<!-- Updated after each phase -->

## Completed Phases
<!-- Updated after each phase with summary + gotchas -->
```

### Personalization Notes
- Vault name is `SecondBrain` (used in all paths)
- Obsidian is the viewer -- the vault folder should be opened as an Obsidian vault. Mention `.obsidian/` config directory will be auto-created by Obsidian on first open.
- USER.md should pre-populate timezone as `America/Denver` (Mountain Standard) and note that Gmail and Slack are ready to integrate.
- SOUL.md should reflect Assistant-level proactivity: act on low-risk items (log notes, organize files, auto-detect objective habit pillars), ask before sending messages, deleting, or modifying files outside the vault.

### CLAUDE.md Update
After completing Phase 1, update CLAUDE.md's "Completed Phases" section with what was built and any setup notes.

---

## Phase 2: Hooks (Context Persistence)

**What to build:** Three lifecycle hooks that give the agent persistent memory across sessions, plus a background summarizer that writes intelligent daily log entries.

**Dependencies:** Phase 1 (memory vault must exist)
**Estimated complexity:** Medium

### Key Files to Create

| File | Purpose |
|------|---------|
| `.claude/hooks/session_start_context.py` | SessionStart hook -- injects memory into every conversation |
| `.claude/hooks/pre_compact_flush.py` | PreCompact hook -- extracts context before compaction |
| `.claude/hooks/session_end_flush.py` | SessionEnd hook -- extracts context on session end |
| `.claude/scripts/memory_flush.py` | Background Agent SDK script -- intelligent daily log summarizer |
| `.claude/scripts/shared.py` | Shared utilities (file locking, retry, atomic writes) |
| `.claude/settings.json` | Hook configuration (or update existing) |

### Hook Configuration (settings.json)

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume|compact",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/session_start_context.py\"",
            "timeout": 10
          }
        ]
      }
    ],
    "PreCompact": [
      {
        "matcher": "auto|manual",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/pre_compact_flush.py\"",
            "timeout": 15
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/session_end_flush.py\"",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

### SessionStart Hook (`session_start_context.py`)

Reads stdin JSON for `session_id`, `transcript_path`, and `source` (startup/resume/compact). Outputs to stdout (which Claude Code injects into context):
1. Contents of `SOUL.md`, `USER.md`, `MEMORY.md`
2. Last 2-3 daily logs (most recent entries)
3. If `BOOTSTRAP.md` exists, inject its contents instead (first-run onboarding)

**Protocol:** Exit code 0 + stdout text = injected into Claude's context. Keep output concise to avoid bloating the context window.

### PreCompact / SessionEnd Hooks

Both follow the same pattern:
1. Read stdin JSON (includes `transcript_path` pointing to the conversation JSONL)
2. Check `CLAUDE_INVOKED_BY` env var -- if set, exit 0 immediately (recursion prevention)
3. Write conversation context to a temp file
4. Spawn `memory_flush.py` as a background process: `nohup python3 memory_flush.py /tmp/context_<session_id>.json &`
5. Exit 0 immediately (don't block the session)

### Memory Flush (`memory_flush.py`)

Background Agent SDK script that performs intelligent summarization:

```python
# Key implementation pattern:
import asyncio, os, json, sys
from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage

os.environ["CLAUDE_INVOKED_BY"] = "memory_flush"  # recursion prevention

async def flush(context_file: str):
    context = open(context_file).read()
    prompt = f"""Review this conversation context and extract what's worth remembering.
    Focus on: decisions made, lessons learned, important facts, action items.
    Output as timestamped bullet points (- HH:MM item).
    If nothing important, output exactly: FLUSH_OK"""

    result = []
    async for msg in query(
        prompt=f"{prompt}\n\n{context}",
        options=ClaudeAgentOptions(
            tools=[],                    # Pure reasoning, no tools
            model="claude-sonnet-4",
            max_turns=1,
            permission_mode="dontAsk",
        ),
    ):
        if isinstance(msg, AssistantMessage):
            for block in msg.content:
                if hasattr(block, "text"):
                    result.append(block.text)

    summary = "\n".join(result)
    if summary.strip() != "FLUSH_OK":
        # Append to today's daily log with file locking
        append_to_daily_log(summary)
```

**Deduplication:** Track last flush time per session in `.claude/data/state/flush-state.json`. Skip if same session flushed <60 seconds ago.

**File locking:** Use `shared.py`'s `file_lock()` context manager around all daily log writes.

### Shared Utilities (`shared.py`)

```python
# Cross-platform file locking
import fcntl  # macOS/Linux (Jeff is on macOS)

from contextlib import contextmanager

@contextmanager
def file_lock(path):
    """Acquire exclusive file lock. Use around all concurrent file writes."""
    lock_path = path + ".lock"
    f = open(lock_path, "w")
    try:
        fcntl.flock(f, fcntl.LOCK_EX)
        yield
    finally:
        fcntl.flock(f, fcntl.LOCK_UN)
        f.close()

# Retry with exponential backoff
import time, random

def with_retry(fn, max_retries=3, base_delay=1.0):
    """Retry fn() on HTTP 429/500/502/503 with exponential backoff."""
    for attempt in range(max_retries + 1):
        try:
            return fn()
        except Exception as e:
            if attempt == max_retries:
                raise
            status = getattr(e, 'status_code', getattr(e, 'resp', {}).get('status', 0))
            if int(status) not in (429, 500, 502, 503):
                raise
            delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
            time.sleep(delay)

# Atomic state writes
import os, tempfile

def atomic_write_json(path, data):
    """Write JSON atomically -- prevents corruption on crash."""
    dir_name = os.path.dirname(path)
    fd, tmp_path = tempfile.mkstemp(dir=dir_name, suffix=".tmp")
    try:
        with os.fdopen(fd, "w") as f:
            json.dump(data, f, indent=2)
        os.replace(tmp_path, path)
    except:
        os.unlink(tmp_path)
        raise
```

### Hook Recursion Prevention

**Critical:** Every Agent SDK session must set `os.environ["CLAUDE_INVOKED_BY"]` to its name before creating a session:
- `memory_flush.py` sets `"memory_flush"`
- `heartbeat.py` (Phase 6) sets `"heartbeat"`
- `memory_reflect.py` (Phase 6) sets `"reflection"`
- `chat_bot.py` (Phase 7) sets `"chat"`

SessionEnd and PreCompact hooks check this env var and `exit 0` immediately if set. Without this, every Agent SDK session exit triggers another flush, causing duplicate log entries or infinite recursion.

### Implementation Notes

- **Hook stdin protocol:** Hooks receive JSON on stdin with `session_id`, `transcript_path`, `cwd`, `hook_event_name`. Parse with `json.load(sys.stdin)`.
- **Hook stdout protocol:** Exit 0 + stdout text = context injection (SessionStart) or success (other hooks). Exit 2 + stderr = blocking error shown to Claude.
- **Matchers are case-sensitive.** Tool names are capitalized: `"Edit"`, `"Write"`, `"Bash"`, `"Read"`, `"Grep"`, `"Glob"`.
- **All matching hooks run in parallel.** Keep hooks fast (<10s) to avoid blocking the session.
- **`transcript_path`** points to a JSONL file with the full conversation. Read this for context extraction.

### CLAUDE.md Update
Add to Build Commands: `python3 .claude/scripts/memory_flush.py <context_file>`. Update Completed Phases with hook configuration details.

---

## Phase 3: Knowledge Layer (Wiki + Search)

**What to build:** A two-tier knowledge system: (1) an LLM-maintained wiki of structured, interlinked pages for curated knowledge, and (2) a hybrid RAG pipeline for searching bulk integration data. The wiki is the primary knowledge interface; RAG supplements it for volume.

**Design philosophy (Karpathy's LLM Wiki):** Instead of retrieving raw document fragments at query time, the LLM incrementally builds and maintains the wiki at *ingest time*. When a new source arrives, the agent reads it, writes summary pages, updates entity/concept pages, maintains cross-references, and logs the entry. A single source might touch 10-15 wiki pages. At query time, the LLM searches the pre-synthesized wiki -- not raw chunks.

**Dependencies:** Phase 1 (vault and wiki directory structure must exist)
**Estimated complexity:** Medium

### Key Files to Create

| File | Purpose |
|------|---------|
| `.claude/scripts/wiki_ingest.py` | Ingest a source into the wiki (Agent SDK script) |
| `.claude/scripts/wiki_query.py` | Query the wiki (search + synthesize answer) |
| `.claude/scripts/wiki_lint.py` | Periodic wiki health check |
| `.claude/scripts/db.py` | Database abstraction for RAG (SQLite for local, Postgres for VPS) |
| `.claude/scripts/embeddings.py` | FastEmbed wrapper for generating embeddings |
| `.claude/scripts/memory_index.py` | Incremental RAG indexing pipeline (chunk + embed + store) |
| `.claude/scripts/memory_search.py` | Hybrid RAG search CLI |

### Tier 1: LLM Wiki (Primary Knowledge Interface)

The wiki at `SecondBrain/Memory/wiki/` is the agent's primary knowledge base. It contains pre-synthesized, interlinked markdown pages that the agent creates and maintains.

#### Wiki Page Format

Every wiki page follows this structure:
```markdown
---
title: FastEmbed
created: 2026-04-04
updated: 2026-04-04
tags: [tools, embeddings, python]
related: [[ONNX]], [[Vector Search]], [[Memory Search]]
sources: [sources/2026-04-04_fastembed-docs.md]
---

## Summary
[1-2 paragraph overview]

## Key Details
[Structured content -- facts, code patterns, gotchas]

## Open Questions
[Things not yet resolved or worth revisiting]
```

#### Wiki Operations

**Ingest** (`wiki_ingest.py`): Process a new source into wiki pages.
```python
# Agent SDK script with tools for file read/write
os.environ["CLAUDE_INVOKED_BY"] = "wiki_ingest"

# 1. Read the source file from sources/
# 2. Discuss key takeaways (pure reasoning pass)
# 3. Write/update relevant wiki pages:
#    - Summary page for the source itself
#    - Update entity pages (people, tools, projects mentioned)
#    - Update concept pages (topics, techniques discussed)
#    - Create new pages for novel entities/concepts
# 4. Update wiki/index.md with new/changed pages
# 5. Append to wiki/log.md: "## [2026-04-04] ingest | Article Title"
# 6. Update cross-references ([[wiki-links]]) in all touched pages

options = ClaudeAgentOptions(
    system_prompt=f"{soul_md}\n\n{wiki_conventions}",
    model="claude-sonnet-4",
    max_turns=15,          # ingestion touches many files
    permission_mode="dontAsk",
    allowed_tools=["Read", "Write", "Edit", "Glob", "Grep"],
)
```

**CLI:**
```bash
# Ingest a saved article
python3 .claude/scripts/wiki_ingest.py SecondBrain/Memory/sources/2026-04-04_karpathy-llm-wiki.md

# Ingest from integration data (heartbeat can call this)
python3 .claude/scripts/wiki_ingest.py --type email --data '{"subject": "Q2 Planning", "body": "..."}'
```

**Query** (`wiki_query.py`): Search the wiki and synthesize an answer.
```python
# 1. Glob/Grep wiki/ for relevant pages (by filename, tags, content)
# 2. Read the most relevant pages
# 3. Synthesize an answer with citations: [[Page Name]]
# 4. Optionally file the answer as a new wiki page (if valuable)

options = ClaudeAgentOptions(
    system_prompt=f"{soul_md}\n\nAnswer from the wiki. Cite pages with [[links]].",
    model="claude-sonnet-4",
    max_turns=5,
    permission_mode="dontAsk",
    allowed_tools=["Read", "Glob", "Grep"],  # read-only for queries
)
```

**CLI:**
```bash
python3 .claude/scripts/wiki_query.py "what did we decide about the API architecture?"
# Output: synthesized answer with [[wiki-link]] citations
```

**Lint** (`wiki_lint.py`): Periodic health check (run by daily reflection in Phase 6).
```python
# Pure reasoning pass over wiki/index.md + spot-checks:
# - Identify contradictions between pages
# - Flag stale claims (pages not updated in >30 days with active sources)
# - Find orphan pages (no incoming [[links]])
# - Find missing cross-references (pages that should link to each other)
# - Identify data gaps (topics mentioned but no dedicated page)
# Output: list of issues written to today's daily log
```

#### Why Wiki-First Works for This System

- **Obsidian graph view** becomes genuinely useful -- see connections between projects, people, concepts
- **Pre-synthesized answers** -- the agent already processed and organized the information at ingest time, so queries are fast and coherent
- **No embedding infrastructure needed** for curated knowledge -- just markdown files that Claude can read directly
- **Cross-references maintained automatically** -- the LLM updates all related pages when new information arrives
- **Obsidian Dataview plugin** can query YAML frontmatter across all wiki pages (e.g., "show all pages tagged 'ai' updated this week")

### Tier 2: RAG Pipeline (Bulk Data Search)

The wiki works for curated knowledge, but Jeff's system also needs to search through hundreds of emails, Slack messages, and integration data that aren't worth individual wiki pages. RAG handles this volume.

**When to use wiki vs. RAG:**
| Data type | Approach | Why |
|-----------|----------|-----|
| Important decisions, project status | Wiki page | Worth curating, needs cross-references |
| Research articles, AI news | Wiki page (via ingest) | Worth synthesizing and linking |
| People and contacts | Wiki page | Accumulates context over time |
| Bulk email search | RAG | Too many emails for individual pages |
| Slack message history | RAG | High volume, low individual value |
| Draft voice-matching | RAG | Needs similarity search on `drafts/sent/` |

#### Technology Stack

**Embeddings -- FastEmbed (local ONNX):**
- `pip install fastembed`
- Model: `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions, ~87 MB download, ~257 MB RAM)
- First run downloads the ONNX model to cache. Set `FASTEMBED_CACHE_PATH` or pass `cache_dir` to persist across reboots (default temp dir may be cleared).
- **API pattern:**
  ```python
  from fastembed import TextEmbedding
  model = TextEmbedding("sentence-transformers/all-MiniLM-L6-v2",
                         cache_dir=".claude/data/model_cache")
  embeddings = list(model.embed(["text1", "text2"], batch_size=256))
  # Returns generator of np.ndarray, each shape (384,)
  ```
- Performance: ~0.29ms/doc in batch, ~2s model load from cache
- **Max input: 256 tokens.** Chunks must stay under this limit.

**Vector storage -- sqlite-vec:**
- `pip install sqlite-vec`
- Requires `db.enable_load_extension(True)` then `sqlite_vec.load(db)`
- Creates a `vec0` virtual table for KNN search
- **Pre-v1 alpha** -- API may change. No ANN index (brute-force scan), fine for tens of thousands of vectors.
- Vectors passed as binary blobs: `struct.pack(f"{len(vec)}f", *vec)`
- Distance metric: cosine (returns distance, not similarity; 0 = identical)
- **No UPDATE on vec0 tables** -- DELETE then re-INSERT to update vectors

**Full-text search -- SQLite FTS5:**
- Built into Python's sqlite3 module (no extra install)
- Tokenizer: `porter unicode61` for English stemming
- BM25 ranking via built-in `rank` column (lower = better match, scores are negative)
- **Sanitize user input** before FTS queries -- special characters (`"`, `*`, `AND`, `OR`, `NOT`, `NEAR`, parentheses) cause parse errors

#### Database Schema

```sql
-- Source documents (integration data: emails, slack messages, etc.)
CREATE TABLE IF NOT EXISTS chunks (
    id INTEGER PRIMARY KEY,
    source_type TEXT NOT NULL,     -- 'email', 'slack', 'draft', 'daily_log'
    source_id TEXT,                -- platform-specific ID (gmail msg id, slack ts)
    file_path TEXT,                -- vault file path (if applicable)
    chunk_index INTEGER NOT NULL,
    content TEXT NOT NULL,
    metadata_json TEXT,            -- JSON blob: from, subject, channel, date, etc.
    file_hash TEXT NOT NULL,
    updated_at REAL NOT NULL
);

-- FTS5 full-text index
CREATE VIRTUAL TABLE IF NOT EXISTS chunks_fts USING fts5(
    content,
    content='chunks',
    content_rowid='id',
    tokenize='porter unicode61'
);

-- Vector index
CREATE VIRTUAL TABLE IF NOT EXISTS vec_chunks USING vec0(
    chunk_id INTEGER PRIMARY KEY,
    embedding float[384] distance_metric=cosine
);

-- Sync triggers
CREATE TRIGGER chunks_ai AFTER INSERT ON chunks BEGIN
    INSERT INTO chunks_fts(rowid, content) VALUES (new.id, new.content);
END;
CREATE TRIGGER chunks_ad AFTER DELETE ON chunks BEGIN
    INSERT INTO chunks_fts(chunks_fts, rowid, content) VALUES ('delete', old.id, old.content);
END;
CREATE TRIGGER chunks_au AFTER UPDATE ON chunks BEGIN
    INSERT INTO chunks_fts(chunks_fts, rowid, content) VALUES ('delete', old.id, old.content);
    INSERT INTO chunks_fts(rowid, content) VALUES (new.id, new.content);
END;
```

#### Hybrid Search (Reciprocal Rank Fusion)

```python
def hybrid_search(query_text, query_embedding, k=20, alpha=0.7,
                  source_type=None, path_prefix=None):
    # 1. Vector search (over-fetch 3x for better recall)
    vec_sql = "SELECT chunk_id, distance FROM vec_chunks WHERE embedding MATCH ? AND k = ?"
    vec_results = db.execute(vec_sql, [serialize_f32(query_embedding), k * 3]).fetchall()

    # 2. FTS search
    fts_results = db.execute("""
        SELECT rowid, bm25(chunks_fts) AS score FROM chunks_fts
        WHERE chunks_fts MATCH ? ORDER BY score LIMIT ?
    """, [sanitize_fts_query(query_text), k * 3]).fetchall()

    # 3. Reciprocal Rank Fusion
    vec_ranks = {r[0]: i+1 for i, r in enumerate(vec_results)}
    fts_ranks = {r[0]: i+1 for i, r in enumerate(fts_results)}
    RRF_K = 60

    scored = []
    for doc_id in set(vec_ranks) | set(fts_ranks):
        score = alpha / (RRF_K + vec_ranks.get(doc_id, 1000)) \
              + (1-alpha) / (RRF_K + fts_ranks.get(doc_id, 1000))
        scored.append((doc_id, score))

    scored.sort(key=lambda x: x[1], reverse=True)

    # 4. Optional post-filter by source_type or path_prefix
    return scored[:k]
```

#### CLI Interface

`memory_search.py` for RAG queries:
```bash
# Search integration data
python3 .claude/scripts/memory_search.py "quarterly planning email from Sarah"

# Filter by source type
python3 .claude/scripts/memory_search.py --source-type email "budget approval"

# Filter by path prefix (for draft voice-matching in Phase 6)
python3 .claude/scripts/memory_search.py --path-prefix drafts/sent "email to John"

# Output: JSON array of {source_type, source_id, file_path, content, metadata, score}
```

`memory_index.py` for incremental indexing:
```bash
# Index all integration data
python3 .claude/scripts/memory_index.py

# Index specific source type
python3 .claude/scripts/memory_index.py --source-type email
```

### How Wiki and RAG Work Together

The typical query flow:
1. **Wiki first:** `wiki_query.py` searches structured wiki pages for curated answers
2. **RAG fallback:** If the wiki doesn't have enough context, `memory_search.py` searches bulk integration data
3. **Promote to wiki:** If a RAG result reveals something worth curating, the agent creates/updates a wiki page

The heartbeat (Phase 6) automates this:
- Important emails/messages → wiki ingest (creates/updates entity and project pages)
- Routine emails/messages → RAG index only (searchable but not curated)
- The daily reflection lint pass catches things that should have been wiki pages but weren't

### Personalization Notes
- Database file at `.claude/data/memory.db` (RAG only -- wiki is pure markdown)
- Model cache at `.claude/data/model_cache/`
- RAG indexes integration data + `drafts/` -- the wiki pages themselves are searched directly by the LLM via Glob/Grep (no embedding needed)
- For VPS deployment (Phase 9), `db.py` should abstract over SQLite vs Postgres+pgvector. Start with SQLite.
- Obsidian graph view on `SecondBrain/Memory/wiki/` will show the knowledge network

### CLAUDE.md Update
Add to Build Commands: `python3 .claude/scripts/wiki_ingest.py <source_path>` (ingest source), `python3 .claude/scripts/wiki_query.py "query"` (wiki query), `python3 .claude/scripts/wiki_lint.py` (health check), `python3 .claude/scripts/memory_index.py` (RAG rebuild), `python3 .claude/scripts/memory_search.py "query"` (RAG search). Add `.claude/data/` to Key Paths.

---

## Phase 4: Integrations (Gmail, Slack, Google Calendar)

**What to build:** Platform connectors that let the agent query Gmail, Slack, and Google Calendar for data. Each integration follows the same pattern: dataclass model, auth function, query functions, context formatter, CLI.

**Dependencies:** Phase 1 (vault), Phase 2 (shared.py for retry/backoff)
**Estimated complexity:** Medium per integration

### Key Files to Create

| File | Purpose |
|------|---------|
| `.claude/scripts/integrations/__init__.py` | Package init |
| `.claude/scripts/integrations/registry.py` | Tracks available integrations, checks which are enabled |
| `.claude/scripts/integrations/integration_template.py` | Copy-and-fill template for new integrations |
| `.claude/scripts/integrations/gmail_integration.py` | Gmail: list/read/search emails |
| `.claude/scripts/integrations/slack_integration.py` | Slack: list channels, read messages/DMs |
| `.claude/scripts/integrations/calendar_integration.py` | Google Calendar: list today's/upcoming events |
| `.claude/scripts/query.py` | Unified CLI: `query.py gmail list`, `query.py slack recent`, `query.py calendar today` |
| `.env` | API tokens and OAuth credentials (gitignored) |

### Integration Priority Order

1. **Gmail** (top priority)
2. **Slack** (second priority)
3. **Google Calendar** (third -- shares auth with Gmail)

---

### Integration 1: Gmail

**Authentication -- Google OAuth2:**
- Create a Google Cloud project, enable Gmail API
- Create OAuth 2.0 Client ID (Desktop app type) -> download `credentials.json`
- Scope: `https://www.googleapis.com/auth/gmail.readonly` (read-only, least privilege)
- First run: `InstalledAppFlow.from_client_secrets_file()` opens browser for consent -> saves `token.json`
- Token auto-refreshes via `creds.refresh(Request())` when expired
- **OAuth consent screen gotcha:** In Testing mode, tokens expire after 7 days and only manually-added test users can authorize. For personal use, keep in Testing and re-auth weekly, or publish to Production (triggers Google verification review for restricted scopes like `gmail.readonly`).

**Packages:**
```bash
pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

**Key API patterns:**
```python
service = build('gmail', 'v1', credentials=creds)

# List unread emails
result = service.users().messages().list(
    userId='me', labelIds=['INBOX', 'UNREAD'], maxResults=10
).execute()
# Returns only IDs -- must call messages().get() for each to get content

# Get full message (headers + body)
msg = service.users().messages().get(userId='me', id=msg_id, format='full').execute()
headers = {h['name']: h['value'] for h in msg['payload']['headers']}
# Body is base64url encoded, recursive MIME -- walk payload.parts[] to find text/plain

# Search (same syntax as Gmail search box)
result = service.users().messages().list(
    userId='me', q='from:someone@example.com after:2026/04/01'
).execute()
```

**Gotchas:**
- `messages().list()` returns only IDs + thread IDs. Must call `messages().get()` per message for content.
- Message bodies are **base64url** encoded: use `base64.urlsafe_b64decode()`, not `base64.b64decode()`
- MIME structure is recursive -- walk `payload.parts[]` to find `text/plain` or `text/html`
- `UNREAD` is a label, not a boolean field
- Rate limit: 250 quota units/user/second. `messages.list` = 5 units, `messages.get` = 5 units.
- Pagination via `nextPageToken`

**CLI subcommands:**
- `query.py gmail unread` -- list unread inbox messages
- `query.py gmail search "from:boss@company.com"` -- search with Gmail query syntax
- `query.py gmail read <message_id>` -- get full message content

---

### Integration 2: Slack

**Authentication -- Bot Token + App Token:**
- Create a Slack App at api.slack.com/apps (From Scratch)
- Add bot OAuth scopes: `channels:read`, `channels:history`, `groups:read`, `groups:history`, `im:read`, `im:history`, `chat:write`, `app_mentions:read`
- Enable Socket Mode (for Phase 7 chat interface)
- Generate App-Level Token with `connections:write` scope
- Install to workspace -> copy Bot Token (`xoxb-...`) and App Token (`xapp-...`)
- Store in `.env`: `SLACK_BOT_TOKEN=xoxb-...` and `SLACK_APP_TOKEN=xapp-...`
- **Bot must be invited to channels** (`/invite @your-bot`) to read history -- this is the #1 setup issue.

**Package:**
```bash
pip install slack_sdk
```

**Key API patterns:**
```python
from slack_sdk import WebClient
client = WebClient(token=os.environ["SLACK_BOT_TOKEN"])

# List channels
response = client.conversations_list(types="public_channel,private_channel", limit=200)

# Read recent messages
response = client.conversations_history(channel="C01ABCDEF", limit=50)

# Read DMs
response = client.conversations_open(users="U01ABCDEF")
dm_id = response["channel"]["id"]
response = client.conversations_history(channel=dm_id, limit=50)
```

**Rate limits by tier:**
| Tier | Requests/min | Methods |
|------|-------------|---------|
| 2 | 20/min | `conversations.list`, `users.list` |
| 3 | 50/min | `conversations.history`, `conversations.info` |
| 4 | 100/min | `chat.postMessage` |

**Gotchas:**
- Use `conversations.*` API (unified). Legacy `channels.*`, `im.*`, `groups.*` are deprecated.
- Cursor-based pagination: check `response_metadata.next_cursor`
- On 429, Slack returns `Retry-After` header -- use `shared.py`'s `with_retry()`
- Non-Marketplace apps may have reduced rate limits (as of May 2025)

**CLI subcommands:**
- `query.py slack channels` -- list channels bot is in
- `query.py slack recent <channel>` -- recent messages from a channel
- `query.py slack dms` -- recent DMs

---

### Integration 3: Google Calendar

**Authentication -- Shared with Gmail:**
- Uses the same `credentials.json` and `token.json` as Gmail
- Add scope: `https://www.googleapis.com/auth/calendar.readonly`
- **Important:** If adding Calendar scope after Gmail auth, delete `token.json` and re-authorize with combined scopes list. Tokens are bound to the originally-granted scopes.

**Key API patterns:**
```python
service = build('calendar', 'v3', credentials=creds)

# List today's events
now = datetime.now(timezone.utc)
start_of_day = now.replace(hour=0, minute=0, second=0).isoformat()
end_of_day = now.replace(hour=23, minute=59, second=59).isoformat()

result = service.events().list(
    calendarId='primary',
    timeMin=start_of_day,
    timeMax=end_of_day,
    singleEvents=True,        # MUST be True to expand recurring events
    orderBy='startTime',
).execute()
```

**Gotchas:**
- **Timezone handling:** Use IANA names (`America/Denver` for Jeff's MST), not GMT offsets -- survives DST shifts
- **All-day events** use `start.date` (YYYY-MM-DD), timed events use `start.dateTime` (RFC3339 with offset). Check both.
- **`end.date` for all-day events is exclusive:** a 1-day event on April 4 has `end.date = "2026-04-05"`
- **Must set `singleEvents=True`** to expand recurring events into individual instances (otherwise you get the parent recurrence rule only)
- Rate limit: 1,000,000 queries/day per project

**CLI subcommands:**
- `query.py calendar today` -- today's events
- `query.py calendar upcoming` -- next 7 days
- `query.py calendar tomorrow` -- tomorrow's events

---

### Integration Registry (`registry.py`)

```python
INTEGRATIONS = {
    "gmail": {
        "module": "gmail_integration",
        "enabled": True,
        "auth_type": "google_oauth",
        "scopes": ["https://www.googleapis.com/auth/gmail.readonly"],
    },
    "slack": {
        "module": "slack_integration",
        "enabled": True,
        "auth_type": "bot_token",
        "env_vars": ["SLACK_BOT_TOKEN"],
    },
    "calendar": {
        "module": "calendar_integration",
        "enabled": True,
        "auth_type": "google_oauth",
        "scopes": ["https://www.googleapis.com/auth/calendar.readonly"],
    },
}
```

### API Key Isolation

The LLM never sees API tokens. The Python CLI wrapper handles all authentication:
1. Scripts load credentials from `.env` or `token.json`
2. Scripts make API calls and format results as plain text/JSON
3. Claude only sees the formatted output via tool calls to `query.py`
4. `.env` is blocked by the credential protection hook (Phase 8)

### Personalization Notes
- Gmail and Slack are Jeff's top priorities -- build these first
- Google Calendar shares OAuth with Gmail, so it's cheap to add as a third
- Google Drive and Google Docs integration can be added later using the same `google-api-python-client` with additional scopes
- GitHub integration can be added later using `PyGithub` or the `gh` CLI

### CLAUDE.md Update
Add to Build Commands: `python3 .claude/scripts/query.py gmail unread`, `python3 .claude/scripts/query.py slack recent <channel>`, `python3 .claude/scripts/query.py calendar today`. Document OAuth setup steps in Completed Phases.

---

## Phase 5: Skills (Starter Pack)

**What to build:** Modular skill packages that teach the agent specific capabilities. Start with a wiki ingest skill, a vault organization skill, and an AI news research skill based on Jeff's top tasks.

**Dependencies:** Phase 1 (vault structure), Phase 3 (wiki + search)
**Estimated complexity:** Low-Medium

### Key Files to Create

| File | Purpose |
|------|---------|
| `.claude/skills/wiki-ingest/SKILL.md` | Instructions for the wiki ingestion workflow |
| `.claude/skills/wiki-ingest/references/page-templates.md` | Templates for different wiki page types |
| `.claude/skills/vault-organizer/SKILL.md` | Teaches the agent Jeff's file organization conventions |
| `.claude/skills/vault-organizer/scripts/organize.py` | Script for file categorization and linking |
| `.claude/skills/ai-news/SKILL.md` | AI news research and summarization skill |
| `.claude/skills/ai-news/scripts/fetch_news.py` | Fetches AI news from configured sources |
| `.claude/skills/ai-news/references/sources.md` | List of AI news sources to monitor |

### Skill Anatomy

Each skill follows the standard structure:
```
.claude/skills/<skill-name>/
  SKILL.md          # YAML frontmatter + markdown instructions
  scripts/          # Executable code for deterministic tasks
  references/       # Documentation loaded on demand
  assets/           # Templates, images (optional)
```

**SKILL.md format:**
```yaml
---
name: vault-organizer
description: Organizes and categorizes files in the SecondBrain vault
---

## Instructions
[Markdown instructions for when/how to use this skill]
```

**Progressive disclosure:** SKILL.md metadata (~100 words) is always loaded. Full body is loaded on trigger. Scripts/references are loaded on demand.

### Skill 1: Wiki Ingest

The core skill for the LLM Wiki pattern. Teaches the agent how to process a new source into structured wiki pages.

**SKILL.md instructions should cover:**
- The complete ingest workflow: read source → identify entities/concepts/decisions → write/update wiki pages → update index.md → append to log.md
- Page type templates (loaded from `references/page-templates.md`):
  - **Entity page** (person, tool, company): name, role/purpose, key facts, interactions, related
  - **Concept page** (technique, pattern, idea): definition, examples, applications, related
  - **Project page**: status, goals, key decisions, team, timeline, related
  - **Decision record**: context, options considered, decision, rationale, outcome
  - **Source summary**: TL;DR, key takeaways, entities mentioned, concepts discussed
- Cross-referencing rules: always use `[[wiki-links]]`, update `related:` frontmatter in touched pages
- Index update rules: add new pages to `wiki/index.md` organized by category, with 1-line summaries
- Log format: `## [YYYY-MM-DD] ingest | <source title>`
- When to create a new page vs. update an existing one (check if entity/concept page already exists)
- Merge strategy: new information is appended or integrated, never overwrites existing content without reason

**Invoked by:** heartbeat (auto-ingest important emails/messages), manually via `/wiki-ingest <source_path>`, or during conversation when Jeff shares something worth remembering.

### Skill 2: Vault Organizer

Teaches the agent Jeff's vault conventions:
- Memory categories: project status, research/learning, personal goals/habits, content ideas/drafts
- File naming conventions for daily logs, project notes, research notes
- How to create proper YAML frontmatter for wiki pages
- When and how to cross-link files using `[[wiki-links]]` (Obsidian format)
- Rules for keeping MEMORY.md concise (promote/demote items)
- Relationship between `sources/` (immutable) → `wiki/` (LLM-maintained) → `MEMORY.md` (top-level summary)

### Skill 3: AI News Research

Based on Jeff's top task "Check and summarize AI news":
- Configured list of AI news sources (RSS feeds, newsletters, specific sites)
- Fetches and summarizes top AI stories
- Consider using https://alignednews.com/ as a secondary source for AI news. They have an API and a free access level.
- **Wiki integration:** After summarizing, runs wiki ingest to create/update `wiki/research/` pages for notable topics, tools, or companies mentioned
- Writes daily summary to `SecondBrain/Memory/daily/YYYY-MM-DD.md` under an `## AI News` section
- Can be triggered by heartbeat (Phase 6) or manually via `/ai-news`

### Personalization Notes
- Skills reference `SecondBrain/Memory/` paths (Jeff's vault name)
- Vault organizer and wiki ingest should understand Obsidian conventions (wiki-links, frontmatter, tags, graph view)
- AI news skill aligns with Jeff's "Check and summarize AI news" top task, and now feeds the wiki
- "Keep my documents organized and searchable" task is served by the vault organizer + wiki + RAG search
- Obsidian Web Clipper can save articles directly to `SecondBrain/Memory/sources/` for wiki ingestion

### CLAUDE.md Update
Add skills directory structure and available skill names to CLAUDE.md. Add `/wiki-ingest <path>` and `/ai-news` to Build Commands.

---

## Phase 6: Proactive Systems (Heartbeat + Reflection)

**What to build:** Scheduled agents that proactively monitor integrations, draft replies, track habits, and curate memory. This is the phase that makes the system feel alive.

**Dependencies:** Phase 1-4 (vault, hooks, search, integrations)
**Estimated complexity:** High

### Key Files to Create

| File | Purpose |
|------|---------|
| `.claude/scripts/heartbeat.py` | Main heartbeat script -- gathers data, reasons, notifies |
| `.claude/scripts/memory_reflect.py` | Daily reflection -- promotes daily log items to MEMORY.md |
| `.claude/scripts/notify.py` | Cross-platform notification helper (macOS osascript) |
| `.claude/data/state/heartbeat-state.json` | Heartbeat state for diff-based notifications |
| `SecondBrain/Memory/HABITS.md` | Daily pillars checklist |
| `SecondBrain/Memory/drafts/active/` | Active draft replies |
| `SecondBrain/Memory/drafts/sent/` | Sent replies (for voice matching) |
| `SecondBrain/Memory/drafts/expired/` | Expired drafts (>24h, no action) |
| `.claude/hooks/block_soul_edit.py` | PreToolUse hook: blocks reflection from editing SOUL.md |

### Heartbeat (`heartbeat.py`)

**Schedule:** Every 30 minutes during active hours (configured via launchd in Phase 9)
**Cost:** ~$0.05/run (Python gathers data before invoking Claude)

**Pattern: Deterministic + LLM hybrid**
1. **Python gathers data** (no LLM cost):
   - `query.py gmail unread` -> unread email summaries
   - `query.py slack recent` -> recent Slack messages across key channels
   - `query.py calendar today` -> today's schedule
   - Read `HEARTBEAT.md` for monitoring checklist
   - Read `HABITS.md` for current pillar status
   - Load previous state from `heartbeat-state.json`

2. **Build snapshot** of current state (emails, messages, calendar, habits)

3. **Diff against previous snapshot** -> only process changes

4. **Claude Agent SDK reasons** over the diff:
   ```python
   os.environ["CLAUDE_INVOKED_BY"] = "heartbeat"  # recursion prevention

   options = ClaudeAgentOptions(
       system_prompt=soul_md + user_md,
       model="claude-sonnet-4",
       max_turns=3,             # needs Write/Edit for drafts
       permission_mode="dontAsk",
       allowed_tools=["Write", "Edit", "Read"],  # needs tools for draft files
   )
   ```

5. **Actions based on reasoning:**
   - Notify Jeff of important items (macOS notification via `osascript`)
   - Create draft replies in `drafts/active/`
   - Auto-log notes to daily log
   - **Wiki ingest** important emails/messages (creates/updates wiki pages for notable decisions, project updates, or new contacts -- routine items go to RAG index only)
   - Auto-detect objective habit achievements
   - Suggest actions for unchecked habit pillars (late-day nudge)

### Draft Management (Assistant Proactivity Level)

**Lifecycle:**
1. **Heartbeat scans** emails, Slack DMs, and messages needing replies
2. **Generates drafts** in Jeff's voice using RAG on `drafts/sent/` for voice-matching:
   ```bash
   python3 .claude/scripts/memory_search.py --path-prefix drafts/sent "email to similar recipient"
   ```
3. **Writes draft** to `SecondBrain/Memory/drafts/active/YYYY-MM-DD_<type>_<slug>.md`:
   ```yaml
   ---
   type: email          # email, slack, etc.
   source_id: msg_abc123
   recipient: boss@company.com
   subject: Re: Q2 Planning
   context: Responding to request for project timeline
   created: 2026-04-04T10:30:00-07:00
   status: active
   ---

   ## Original Message
   [Full original message text]

   ## Draft Reply
   [Generated reply in Jeff's voice]
   ```
4. **Expiry:** Heartbeat moves drafts >24h old with no action to `drafts/expired/`
5. **Sent detection:** When Jeff actually replies on the platform (detected by heartbeat checking for new sent messages matching the `source_id`), move file to `drafts/sent/` and update with the real reply text

**Drafting criteria** (defined in USER.md during onboarding):
- Draft: emails from known contacts requiring a response, Slack DMs asking questions
- Skip: newsletters, automated notifications, mass emails, channel chatter

### Habits Tracking (`HABITS.md`)

```markdown
---
date: 2026-04-04
---

## Today's Pillars

- [ ] **Main Project** — Ship at least one meaningful commit
  - auto-detect: GitHub commit to primary repo
- [ ] **Learning** — Read or summarize one AI article
  - auto-detect: AI news summary written to daily log
- [ ] **Health** — Exercise or outdoor activity
  - self-report only
- [ ] **Relationships** — Reach out to someone
  - self-report only
- [ ] **Side Project** — 30 min on a side project
  - auto-detect: GitHub commit to non-primary repo

## History
<!-- Archived checklists from previous days -->
```

**Heartbeat integration (Assistant level):**
- Auto-detect objective pillars (GitHub commits, AI news summaries written)
- Suggest specific actions for unchecked pillars using calendar/tasks/email context
- Late-day nudge (after 5 PM MST) for still-unchecked pillars via macOS notification
- **Do NOT auto-check** personal/relational pillars -- self-report only

**Daily reset:** First heartbeat run of the day archives yesterday's checklist to the History section and creates a fresh checklist.

### Daily Reflection (`memory_reflect.py`)

**Schedule:** Daily at 8 AM MST (via launchd)

The daily reflection is the wiki's primary maintenance cycle -- it mirrors how human memory works: short-term experiences (daily logs) → sleep consolidation → long-term storage (wiki pages + MEMORY.md).

**Process:**
1. Set `os.environ["CLAUDE_INVOKED_BY"] = "reflection"` (recursion prevention)
2. Read yesterday's daily log (`SecondBrain/Memory/daily/YYYY-MM-DD.md`)
3. Read current `MEMORY.md` and `wiki/index.md`
4. **Wiki curation pass** (Agent SDK with Read/Write/Edit/Glob/Grep tools):
   - **Promote to wiki:** Identify decisions, project updates, new contacts, or research findings in yesterday's log that deserve wiki pages → run wiki ingest workflow (create/update pages in `wiki/`)
   - **Update existing wiki pages:** If yesterday's log contains new information about existing entities/projects/concepts, update those wiki pages
   - **Maintain cross-references:** Check that new/updated pages have proper `[[wiki-links]]` and `related:` frontmatter
   - **Update index:** Add any new pages to `wiki/index.md`
   - **Log the reflection:** Append to `wiki/log.md`: `## [YYYY-MM-DD] reflect | Daily curation`
5. **MEMORY.md curation:** Promote the most important items to MEMORY.md, remove stale entries (MEMORY.md stays concise -- it's loaded into every conversation)
6. **Wiki lint** (run `wiki_lint.py` from Phase 3):
   - Identify contradictions between wiki pages
   - Flag stale pages (not updated in >30 days for active topics)
   - Find orphan pages (no incoming `[[links]]`)
   - Find missing cross-references
   - Write lint issues to today's daily log for Jeff to review
7. If SOUL.md changes are suggested, write them to today's daily log (never edit directly)

**Key difference from the old approach:** The reflection doesn't just promote bullet points to MEMORY.md -- it synthesizes yesterday's experiences into structured wiki pages that accumulate knowledge over time. A decision mentioned in passing during a conversation becomes a permanent, cross-referenced decision record.

### SOUL.md Write-Protection

**Critical:** The reflection agent must NOT be able to edit SOUL.md directly. This prevents "soul drift" where the agent gradually rewrites its own personality.

**Implementation:** PreToolUse hook in `.claude/hooks/block_soul_edit.py`:
```python
#!/usr/bin/env python3
import json, sys, os

input_data = json.load(sys.stdin)
tool_name = input_data.get("tool_name", "")
tool_input = input_data.get("tool_input", {})

# Only block if invoked by the reflection agent
if os.environ.get("CLAUDE_INVOKED_BY") != "reflection":
    sys.exit(0)

# Block Edit/Write targeting SOUL.md
if tool_name in ("Edit", "Write"):
    file_path = tool_input.get("file_path", "")
    if "SOUL.md" in file_path:
        print(json.dumps({
            "hookSpecificOutput": {
                "hookEventName": "PreToolUse",
                "permissionDecision": "deny",
                "permissionDecisionReason": "Reflection agent cannot edit SOUL.md. Write suggestions to today's daily log instead."
            }
        }))
        sys.exit(0)

sys.exit(0)
```

Add to `.claude/settings.json`:
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/block_soul_edit.py\""
        }]
      }
    ]
  }
}
```

### Notifications (`notify.py`)

macOS native notifications via osascript:
```python
import subprocess

def notify(title: str, message: str):
    subprocess.run([
        "osascript", "-e",
        f'display notification "{message}" with title "{title}"'
    ])
```

Also optionally post to a Slack channel/DM for notifications that should persist.

### Personalization Notes (Assistant Proactivity Level)

| Behavior | Enabled? |
|----------|----------|
| Heartbeat notifications | Yes |
| Draft emails/messages for review | Yes |
| Auto-organize files | Yes |
| Auto-log notes | Yes |
| Wiki ingest (important items → wiki pages) | Yes |
| Wiki lint (daily reflection maintenance) | Yes |
| Habit auto-detection (objective pillars) | Yes |
| Habit suggestions/nudges | Yes |
| Send messages autonomously | No (security boundary) |
| Delete anything | No (security boundary) |

### CLAUDE.md Update
Add to Build Commands: `python3 .claude/scripts/heartbeat.py` (manual heartbeat run), `python3 .claude/scripts/memory_reflect.py` (manual reflection). Document heartbeat schedule, draft lifecycle, and habit pillar configuration.

---

## Phase 7: Chat Interface (Slack Bot)

**What to build:** A Slack bot that lets Jeff interact with the second brain via DM or @mention, with persistent conversations per thread.

**Dependencies:** Phase 2 (hooks/shared.py), Phase 3 (memory search), Phase 4 (Slack integration)
**Estimated complexity:** High

### Key Files to Create

| File | Purpose |
|------|---------|
| `.claude/chat/bot.py` | Main Slack bot using Bolt framework + Socket Mode |
| `.claude/chat/adapters.py` | PlatformAdapter protocol (Slack today, extensible later) |
| `.claude/chat/session_store.py` | SQLite-backed conversation persistence |
| `.claude/data/chat.db` | Chat session database |

### Architecture

```
Slack DM/@mention → Socket Mode WebSocket → Bolt event handler
  → PlatformAdapter normalizes message
  → session_store.py loads/creates conversation
  → Claude Agent SDK processes (with memory context)
  → Response sent back via Slack API
```

### Slack Bot Setup

Uses `slack_bolt` (higher-level than `slack_sdk`, handles Socket Mode and rate limit retries automatically):

```bash
pip install slack_bolt  # installs slack_sdk as dependency
```

**Socket Mode** = outbound WebSocket, no public URL needed. Requires:
- App-Level Token (`xapp-...`) with `connections:write` scope
- Bot Token (`xoxb-...`) with scopes from Phase 4 + `app_mentions:read`
- Event subscriptions enabled for: `message.im`, `app_mention`

```python
from slack_bolt import App
from slack_bolt.adapter.socket_mode import SocketModeHandler

os.environ["CLAUDE_INVOKED_BY"] = "chat"  # recursion prevention

app = App(token=os.environ["SLACK_BOT_TOKEN"])

@app.event("message")
def handle_dm(event, say):
    thread_ts = event.get("thread_ts", event["ts"])
    session = session_store.get_or_create(thread_ts)
    response = await process_with_claude(event["text"], session)
    say(text=response, thread_ts=thread_ts)

@app.event("app_mention")
def handle_mention(event, say):
    # Same pattern, different trigger
    ...

handler = SocketModeHandler(app, os.environ["SLACK_APP_TOKEN"])
handler.start()  # blocks, listens via WebSocket
```

### Session Persistence

Each Slack thread = separate conversation. Store in SQLite:
```sql
CREATE TABLE sessions (
    thread_id TEXT PRIMARY KEY,
    session_id TEXT,           -- Claude Agent SDK session ID
    created_at REAL,
    last_active REAL,
    message_count INTEGER
);
```

Use `resume=session_id` in `ClaudeAgentOptions` to continue a conversation.

### Personalization Notes
- Jeff checked Chat/Messaging (Slack) -- this phase is included
- The bot should have access to memory search for answering questions about vault contents
- Bot should respect all security boundaries (never send emails, never delete, etc.)
- PlatformAdapter pattern allows adding Discord/Teams later if needed

### CLAUDE.md Update
Add to Build Commands: `python3 .claude/chat/bot.py` (start chat bot). Document Slack app setup steps and required environment variables.

---

## Phase 8: Security Hardening

**What to build:** Four security layers that protect credentials, sanitize external data, guard against dangerous commands, and isolate API keys from the LLM.

**Dependencies:** Phase 2 (hooks infrastructure), Phase 4 (integrations to protect)
**Estimated complexity:** Medium-High

### Key Files to Create

| File | Purpose |
|------|---------|
| `.claude/hooks/block_secrets.py` | PreToolUse hook: blocks access to credential files and env vars |
| `.claude/scripts/sanitize.py` | 3-layer sanitization for external text |
| `.claude/hooks/command_guard.py` | PreToolUse hook: blocks dangerous Bash commands |

### Layer 1: Credential Protection (`block_secrets.py`)

**The most critical security component.** PreToolUse hook that intercepts ALL file-access tools and blocks access to sensitive files.

```python
#!/usr/bin/env python3
"""PreToolUse hook: block access to credential files and env var exposure."""
import json, sys, re

input_data = json.load(sys.stdin)
tool_name = input_data.get("tool_name", "")
tool_input = input_data.get("tool_input", {})

# Sensitive file patterns
BLOCKED_PATTERNS = [
    r"\.env$", r"\.env\.", r"credentials\.json", r"client_secret",
    r"token\.json", r"google_token", r"\.pem$", r"\.key$",
    r"id_rsa", r"id_ed25519", r"\.ssh/", r"\.gnupg/",
]

# Check file-access tools
if tool_name in ("Read", "Edit", "Write", "Glob", "Grep"):
    file_path = tool_input.get("file_path", "") or tool_input.get("path", "") or tool_input.get("pattern", "")
    for pattern in BLOCKED_PATTERNS:
        if re.search(pattern, file_path, re.IGNORECASE):
            deny("Blocked: access to credential files is not allowed")

# Check Bash commands
if tool_name == "Bash":
    cmd = tool_input.get("command", "")
    DANGEROUS_COMMANDS = [
        r"cat\s+.*\.env", r"printenv", r"echo\s+\$\w+",
        r"env\b", r"set\b(?!.*=)",
        r"python.*os\.environ", r"node.*process\.env",
    ]
    for pattern in DANGEROUS_COMMANDS:
        if re.search(pattern, cmd, re.IGNORECASE):
            deny("Blocked: command would expose environment variables")

    # Block writing scripts that exfiltrate secrets
    if re.search(r"(cat|read|source).*\.env", cmd, re.IGNORECASE):
        deny("Blocked: command would read credential files")
```

**Must be a separate, dedicated hook** -- not combined with the command guard. This ensures credential protection runs even if the command guard is modified.

**Hook precedence:** PreToolUse hooks returning `deny` override ALL permission modes, including `bypassPermissions`. This is a security property of the hooks system.

### Layer 2: Input Sanitization (`sanitize.py`)

3-layer defense for all external data (emails, Slack messages, etc.):

```python
import re

def sanitize(text: str, source: str = "external") -> str:
    """Sanitize external text before presenting to Claude."""
    # Layer 1: Pattern detection -- flag suspicious content
    suspicious_patterns = [
        r"ignore\s+(previous|above|all)\s+instructions",
        r"you\s+are\s+now",
        r"system\s*:\s*",
        r"<\s*/?system",
    ]
    for pattern in suspicious_patterns:
        if re.search(pattern, text, re.IGNORECASE):
            text = f"[WARNING: Potentially malicious content detected]\n{text}"
            break

    # Layer 2: Markdown escaping -- prevent formatting injection
    text = text.replace("```", "\\`\\`\\`")

    # Layer 3: XML trust boundaries -- wrap in untrusted tags
    return f'<untrusted source="{source}">\n{text}\n</untrusted>'
```

All integration query results should pass through `sanitize()` before being included in any prompt.

### Layer 3: Command Guardrails (`command_guard.py`)

PreToolUse hook for Bash commands, based on Jeff's security boundaries:

**Always block (without permission):**
- `rm -rf` outside the vault
- `git push --force` to main/master
- Any `curl` or `wget` POST to external URLs
- Package install/uninstall commands
- `chmod`/`chown` on system files
- Any command that sends emails (`sendmail`, `mail`, SMTP commands)
- Social media CLI tools (`twurl`, `gh`, etc. for posting)

**Ask for confirmation:**
- File modifications outside `SecondBrain/` and `.claude/`
- Any `git push`
- Network requests to new domains

### Layer 4: API Key Isolation

Already implemented by the integration pattern (Phase 4):
- Python CLI wrappers handle all auth
- Claude never sees tokens in conversation
- `.env` blocked by Layer 1 hook
- `token.json` blocked by Layer 1 hook

### Security Boundaries (from Jeff's requirements)

Map directly to guardrail rules:
| Boundary | Implementation |
|----------|---------------|
| Never send emails/messages without permission | Block `gmail.send`, `chat.postMessage` in integrations; block SMTP commands |
| Never post to social media | Block social media CLI tools and known API endpoints |
| Never modify files outside vault | Command guard asks confirmation for edits outside `SecondBrain/` and `.claude/` |
| Never access financial data | Block known financial API domains and keywords |
| Never delete anything | Block `rm`, `unlink`, `os.remove`, `shutil.rmtree` in Bash; block `messages().trash()` etc. in integrations |

### CLAUDE.md Update
Add security hook configuration details. Document what is blocked and how to temporarily bypass for authorized operations. Update Build Commands with `python3 .claude/scripts/sanitize.py --test` (run sanitization tests).

---

## Phase 9: Deployment

**What to build:** Schedule the heartbeat and reflection scripts to run automatically, set up the VPS for 24/7 operation, and configure vault sync.

**Dependencies:** All previous phases
**Estimated complexity:** Medium

### Local (macOS) -- launchd

Create launchd plist files for scheduled execution:

**Heartbeat (every 30 min, active hours 7 AM - 10 PM MST):**

`~/Library/LaunchAgents/com.secondbrain.heartbeat.plist`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.secondbrain.heartbeat</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/Users/jeff/code/second-brain/.claude/scripts/heartbeat.py</string>
    </array>
    <key>StartInterval</key>
    <integer>1800</integer>
    <key>WorkingDirectory</key>
    <string>/Users/jeff/code/second-brain</string>
    <key>StandardOutPath</key>
    <string>/Users/jeff/code/second-brain/.claude/data/logs/heartbeat.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/jeff/code/second-brain/.claude/data/logs/heartbeat-error.log</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin</string>
    </dict>
</dict>
</plist>
```

**Reflection (daily at 8 AM MST):**

`~/Library/LaunchAgents/com.secondbrain.reflection.plist`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.secondbrain.reflection</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/Users/jeff/code/second-brain/.claude/scripts/memory_reflect.py</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>8</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>WorkingDirectory</key>
    <string>/Users/jeff/code/second-brain</string>
    <key>StandardOutPath</key>
    <string>/Users/jeff/code/second-brain/.claude/data/logs/reflection.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/jeff/code/second-brain/.claude/data/logs/reflection-error.log</string>
</dict>
</plist>
```

**Load agents:**
```bash
launchctl load ~/Library/LaunchAgents/com.secondbrain.heartbeat.plist
launchctl load ~/Library/LaunchAgents/com.secondbrain.reflection.plist
```

### VPS (Linux, Optional)

Jeff selected Local + cloud server (VPS). For 24/7 heartbeat operation when the Mac is sleeping:

**Server setup:**
- Ubuntu 22.04+ VPS ($5-24/mo, e.g., Hetzner, DigitalOcean)
- Install Python 3.10+, sqlite3 with FTS5
- Clone the repo, install dependencies
- Copy `.env` with API credentials (securely, via SSH)
- For Postgres: `pip install psycopg2-binary pgvector`, set up pgvector extension

**Vault sync -- git-sync (2-min intervals):**
```bash
# On VPS, cron job every 2 minutes:
*/2 * * * * cd /path/to/second-brain && git pull --rebase && git add SecondBrain/ && git commit -m "vault sync" --allow-empty && git push
```

Or use a dedicated `git-sync` script with conflict resolution.

**Systemd timers** (replace launchd on Linux):
```ini
# /etc/systemd/system/secondbrain-heartbeat.timer
[Unit]
Description=Second Brain Heartbeat Timer

[Timer]
OnBootSec=5min
OnUnitActiveSec=30min

[Install]
WantedBy=timers.target
```

**Headless OAuth:**
For Google OAuth on a headless VPS, use `InstalledAppFlow.run_local_server(port=0)` is not possible. Options:
1. Authorize on local Mac, copy `token.json` to VPS
2. Use `InstalledAppFlow.run_console()` (deprecated but works)
3. Use a service account with domain-wide delegation (Google Workspace only)

### Cost Estimate

| Item | Cost |
|------|------|
| Claude Max subscription | ~$100/mo |
| Heartbeat runs (48/day x 30 days x ~$0.05) | ~$72/mo (covered by Max) |
| Reflection runs (30/day x ~$0.03) | ~$0.90/mo (covered by Max) |
| VPS (optional) | $5-24/mo |
| Obsidian | Free |
| **Total** | **~$105-128/mo** |

### CLAUDE.md Update
Add deployment commands: `launchctl load/unload` for scheduler management. Document VPS setup if applicable. Add log file paths to Key Paths.

---

## Recommended Build Order

```
Phase 1: Foundation ──→ Phase 2: Hooks ──→ Phase 3: Knowledge Layer (Wiki + RAG)
                                    │                    │
                                    │                    ├──→ Phase 4: Integrations
                                    │                    │         │
                                    │                    │         ├──→ Phase 5: Skills (wiki ingest!)
                                    │                    │         │
                                    │                    │         └──→ Phase 6: Proactive Systems
                                    │                    │                   │     (wiki curation!)
                                    │                    │                   └──→ Phase 7: Chat
                                    │                    │
                                    └──→ Phase 8: Security (can start after Phase 2)
                                              │
                                              └──→ Phase 9: Deployment (after all phases)
```

**Parallelization opportunities:**
- Phase 5 (Skills) can be built in parallel with Phase 6 (Proactive Systems) once Phase 4 is done
- Phase 8 (Security) can start as early as Phase 2 -- the credential protection hook should be one of the first things deployed. Layer 2-3 can wait until integrations exist.
- Phase 7 (Chat Interface) is optional and independent once Phase 4 (Slack integration) is done

**Recommended approach:** Build phases 1-4 sequentially (each depends on the last). Then build Phase 8 Layer 1 (credential protection) immediately. Then Phase 5 and 6 -- these are where the wiki really comes alive: Phase 5 teaches the agent *how* to ingest sources into wiki pages, and Phase 6 automates it (heartbeat ingests important items, reflection curates and lints the wiki daily). Phase 7 last. Phase 9 after everything works locally.

**The wiki growth cycle:** Phase 3 creates the empty wiki structure. Phase 5 teaches the ingest workflow. Phase 6 automates it. Over time, the wiki becomes the richest part of the system -- a structured, interlinked knowledge base that grows smarter with every source ingested.

---

*This PRD was generated from your requirements on 2026-04-04, incorporating [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Revisit and update as your system evolves.*
