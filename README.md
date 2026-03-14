# Mneme (Μνήμη)

**Self-evolving knowledge database. Own your memory. Let the agents come and go.**

*Named after the Greek Titaness of Memory, mother of the Muses.*

![Mneme Architecture](docs/mneme-architecture.svg)

---

## The Problem

Every AI memory system today solves conversation replay — remembering what was said across chat sessions. But that's not what most people actually need.

You need to know that the car was serviced in November, that you researched five translation tools last month, and that the contractor still hasn't sent the kitchen quote — across completely unrelated domains, searchable in natural language, from any device.

That's not conversation memory. That's a **knowledge database**.

## What Mneme Does

Mneme is a structured, self-evolving knowledge database accessible from any AI agent via MCP, and from any device via a web frontend.

- **Ingest everything** — markdown notes, URLs, PDFs, emails (starting with markdown)
- **Organize by domain** — household, research, contacts, finance, recipes — domains evolve automatically as new knowledge arrives
- **Entity graph** — people, vehicles, services, projects are first-class objects with aliases and relationships
- **Hybrid search** — semantic similarity + full-text + structured attributes, fused by Reciprocal Rank Fusion
- **Self-evolving schema** — the AI creates new domains and discovers new attribute fields freely. No rigid taxonomy to maintain
- **Self-hosted** — your data stays on your infrastructure
- **Vendor-independent** — Claude, OpenClaw, local LLMs, n8n, or any future MCP client can plug in
- **AI-native, not AI-dependent** — core search runs entirely in PostgreSQL. AI enhances, but isn't required

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│  INGESTION                                                │
│  markdown → parse → classify domain → extract entities    │
│           → embed → store in Supabase                     │
└────────────────────────┬─────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  SUPABASE (self-hosted PostgreSQL + pgvector)             │
│                                                           │
│  knowledge ←→ entities ←→ domains (auto-evolving)         │
│  Hybrid search: semantic + full-text + structured         │
│  Schema evolution: fully automatic via triggers            │
└────────────┬─────────────────────────┬───────────────────┘
             ↓                         ↓
┌──────────────────────┐    ┌──────────────────────────────┐
│  MCP SERVER           │    │  VERCEL FRONTEND              │
│  11 tools             │    │  Natural language search      │
│                       │    │  Browse by domain             │
│  Claude, OpenClaw,    │    │  Any device, any browser      │
│  n8n, CLI, any agent  │    │                               │
└──────────────────────┘    └──────────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Database | PostgreSQL 15 + pgvector (self-hosted Supabase) |
| Search | HNSW vectors + GIN full-text + GIN JSONB + trigram |
| API | PostgREST + custom RPC functions |
| MCP Server | TypeScript, @modelcontextprotocol/sdk, stdio transport |
| Frontend | Next.js, Tailwind, Supabase JS |
| Ingestion | Python CLI with frontmatter parsing + watch mode |
| Embeddings | OpenAI ada-002, Ollama (local GPU), or none |

## MCP Tools

| Tool | Description |
|------|-------------|
| `search` | Hybrid search across all knowledge (semantic + FTS + fuzzy) |
| `ingest_markdown` | Parse and store markdown with domain classification |
| `create_domain` | AI creates new domains freely |
| `browse_domain` | List entries with attribute filtering |
| `add_entity` | Create/merge entities (person, vehicle, service, ...) |
| `get_entity` | Fuzzy resolve by name or alias |
| `link_entities` | Create relationships between entities |
| `inspect_schema` | View discovered fields and evolution history |
| `update_knowledge` | Modify existing entries |
| `brain_stats` | Overview of the knowledge base |
| `list_domains` | All domains with entry counts |

## Example Queries

```
"When did we last service the car?"
→ resolve_entity("the car") → VW Tiguan
→ hybrid_search filtered by entity
→ maintenance record with date, mileage, cost

"Show me all AI translation tool URLs I bookmarked."
→ hybrid_search("AI translation tools")
→ filter source_type + entity_type=service
→ 5 services with URLs, pricing, evaluation notes

"Which recipes use sourdough starter?"
→ domain "recipes" was auto-created last week
→ hybrid_search with domain filter
→ 3 matching entries with ingredients
```

## How It Differs from Mem0, Engram & Others

The AI memory space is crowded. Here's why Mneme exists separately:

| | Mem0 / Engram | Mneme |
|---|---|---|
| **Purpose** | Conversation memory (chat replay) | Structured knowledge database |
| **Data model** | Flat memories | Domains + entities + relationships |
| **Input** | Conversations only | Markdown, PDFs, URLs, emails |
| **Schema** | Fixed | Self-evolving (full auto) |
| **LLM dependency** | Required for basic ops | Core runs in PostgreSQL alone |
| **Storage** | Vector DB / SQLite | PostgreSQL (universal, queryable) |
| **Multi-domain** | No | Core feature |

> The competition stores memories. Mneme stores knowledge.

## Status

🏗️ **Alpha** — Architecture designed, implementation in testing.

- [x] Database schema & migrations
- [x] Hybrid search function (RRF)
- [x] Auto-evolving schema triggers
- [x] Entity resolution with fuzzy matching
- [x] MCP server with 11 tools
- [x] Markdown ingestion CLI
- [x] Frontend search UI
- [ ] End-to-end testing against live Supabase
- [ ] Embedding dimension configuration (1536 vs 768)
- [ ] Search relevance tuning with real data
- [ ] PDF and URL ingestion
- [ ] Email ingestion

## Getting Started

> Full setup documentation coming after alpha testing.

```bash
# 1. Self-hosted Supabase
git clone --depth 1 https://github.com/supabase/supabase
cd supabase/docker && cp .env.example .env
# Edit .env, then:
docker compose up -d

# 2. Apply schema
psql $DATABASE_URL -f supabase/migrations/001_initial_schema.sql
psql $DATABASE_URL -f supabase/migrations/002_functions.sql
psql $DATABASE_URL -f supabase/migrations/003_rls_policies.sql

# 3. MCP Server
cd mcp-server && npm install && npm run build

# 4. Ingest your notes
pip install supabase python-frontmatter
python tools/ingest_markdown.py /path/to/your/notes/
```

## Credits

Architecture and diagrams created with **Claude Code**.

Concept developed over six months through multiple iterations, with inspiration from [@NateBJones](https://youtu.be/japT66frdhM?si=b57zv_44Y6DRtEqb) on building AI knowledge systems.

## License

MIT — see [LICENSE](LICENSE) for details.
