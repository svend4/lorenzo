# Lorenzo — Knowledge OS Research Monorepo

![Python](https://img.shields.io/badge/language-Python%203.11%2B-3776ab?logo=python) ![Docs](https://img.shields.io/badge/docs-2815%20files-blue) ![Framework](https://img.shields.io/badge/framework-docs--toolkit%20v0.3.0-green) ![Scripts](https://img.shields.io/badge/scripts-187%2B-orange) ![Tests](https://img.shields.io/badge/tests-546%2B-brightgreen) ![License](https://img.shields.io/badge/license-GNU%20AGPL%20v3-blue) ![Status](https://img.shields.io/badge/status-Production%20Ready-brightgreen)

**Lorenzo** is a comprehensive research monorepo containing:

1. **Knowledge Base** (~2.9 million words, 2815 markdown files): Deep analysis of **Svyazi 2.0** (community intelligence platform), 22 Habr-projects, Anthropic career analysis, technology combinations, and AI collaborations
2. **docs-toolkit** (Python v0.3.0): Full-featured RAG/agent/workflow framework with 489 modules, 546 test files, and 187+ processing scripts
3. **Scripts Ecosystem**: 187 batch scripts organized in 24 groups (reports, quality, analytics, NLP, content generation, CI/CD, automation)
4. **MCP Server**: 15-tool integration with Claude Desktop for card management, proposal generation, RFC tracking, and semantic search

The project is production-ready with **96% Go/No-Go score**, full CI/CD pipeline, and 15 completed development phases.

---

## 📚 Project Overview

### Core Assets

**Research Database** (`docs/`)
- **01-svyazi/**: Architecture and MVP specs for Svyazi 2.0 community intelligence platform
- **02-anthropic-vacancies/**: Analysis of 436 Anthropic job postings, 12 career clusters
- **03-technology-combinations/**: 40+ technology synergies and integration patterns
- **04-ai-collaborations/**: 5 OSS ensembles from GitHub projects
- **05-habr-projects/**: 22 analyzed Russian tech projects with detailed breakdowns
- **contacts/**: 32 author contact files ready for outreach
- **nautilus/**: NPP v1.1 RFC + 8 companion papers for distributed protocols
- **lorenzo-agent/**: System prompt and documentation for Lorenzo Catalyst Agent
- **templates/**: 23 reusable document templates
- **obsidian/**: 524-file export for Obsidian vault integration

**Python Framework** (`docs-toolkit/`)
- 489 modules providing RAG, agent orchestration, workflow execution, evaluation, and federation
- 546 unit tests with comprehensive coverage
- OpenAI-compatible HTTP gateway (FastAPI)
- MCP server with 15 tools for Claude Desktop
- Semantic indexing (TF-IDF + sentence-transformers)
- CardEnvelope contract system for unified content representation

**Automation Scripts** (`scripts/`)
- 24 organized groups (reports, quality, analytics, NLP, content, CI/CD, workflow)
- 187 individual processing scripts
- Orchestrator: `improve_run_all.py --smart/--fast/--group/--parallel`
- Support for dry-run, incremental updates, and batch processing

---

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/svend4/lorenzo.git
cd lorenzo

# Install Python framework (optional, scripts work without it)
pip install -e docs-toolkit/
pip install anthropic fastapi uvicorn streamlit sentence-transformers  # optional deps

# Or, for minimal setup (scripts-only)
python -m pip install --upgrade pip
```

### Key Entry Points

**Research Database Navigation**
```bash
# View current status
cat README.md                     # This file
cat docs/PROGRESS.md             # MVP progress (64%, 7/11 milestones)
cat docs/SCORING.md              # Go/No-Go score (96%)

# Explore Svyazi 2.0
cat docs/01-svyazi/README.md
cat docs/svyazi-2-0/README.md

# Find a project
cat docs/CONTACTS.md             # All 32 authors
grep -r "AgentFS" docs/          # Find specific project
```

**Run Processing Scripts**
```bash
# See all 24 script groups
python scripts/improve_run_all.py --group list

# Run specific group
python scripts/improve_run_all.py --group reports     # Generate metrics & reports
python scripts/improve_run_all.py --group quality    # Spelling, readability, links
python scripts/improve_run_all.py --group analytics  # Citation index, topic model, TF-IDF
python scripts/improve_run_all.py --group deeptext   # NLP: TOC, NER, BM25, graph
python scripts/improve_run_all.py --group content    # Autofill, links, gap-filling

# Run smart mode (skips low-value runs)
python scripts/improve_run_all.py --smart

# Parallel execution
python scripts/improve_run_all.py --parallel 4
```

**Start HTTP Gateway**
```bash
# Launch OpenAI-compatible API
python scripts/gateway.py                # Port 8083
python scripts/gateway.py --port 9000    # Custom port

# Test endpoint
curl http://localhost:8083/api/health
curl -X POST http://localhost:8083/api/ask \
  -H "Content-Type: application/json" \
  -d '{"query": "агент с памятью", "top_k": 5}'

# Browse Swagger UI
open http://localhost:8083/docs
```

**MCP Server (Claude Desktop)**
```bash
# Start MCP server in stdio mode
python scripts/mcp_server.py

# Add to Claude Desktop config (~/.claude/claude_desktop_config.json):
{
  "mcpServers": {
    "lorenzo": {
      "command": "python",
      "args": ["/path/to/lorenzo/scripts/mcp_server.py"]
    }
  }
}
```

**Streamlit Review Queue**
```bash
streamlit run scripts/review_queue.py
# → http://localhost:8501
```

---

## 📊 Current Status (2026-05-15)

### Completion Metrics

| Asset | Status | Metric |
|-------|--------|--------|
| **Knowledge Base** | ✅ Complete | 2815 markdown files, ~2.9M words, HEALTH 99/100, METRICS 97.9/100 |
| **Habr Project Analysis** | ✅ Complete | 22 projects, 32 contact files, all with detailed breakdowns |
| **docs-toolkit** | ✅ v0.3.0 | 489 modules, 546 test files, 220+ sprints |
| **Scripts Ecosystem** | ✅ Mature | 187 scripts in 24 groups |
| **MCP Server** | ✅ 15 tools | read (11), write (6): add_card, update_state, propose_integration |
| **HTTP Gateway** | ✅ Production | OpenAI-compatible, 5 operations, dedup, passages sync |
| **Claude Skills** | ✅ | 28 skills in `.claude/skills/` |
| **CI/CD Pipeline** | ✅ | 5 jobs (syntax/unit/MCP/templates/catalog), auto-PR with metrics |
| **Knowledge OS Prototype** | ✅ Phases 0-15 | RFC system, 1005 approved cards, 23 proposals, lifecycle, decay/restore |

### MVP Progress: 64% (7/11 Milestones)
1. ✅ Vertical slice (1632 cards, 2500+ edges)
2. ✅ Retrieval loop (BM25 + TF-IDF + hybrid)
3. ✅ Consolidation (CI daily, lifecycle promote)
4. ✅ Collaboration finder (9 projects, 23 proposals)
5. ✅ Gateway & enrichment (OpenAI API, write-back)
6. ✅ RFC & semantic layer (3 RFC accepted, ST+TF-IDF)
7. ✅ Autonomous intelligence (decay, audit, watcher)

### Go/No-Go Score: **96** 🟢

---

## 🏗️ Architecture

### Directory Structure

```
lorenzo/
├── README.md                           # Overview
├── CHANGELOG.md                        # Auto-generated changelog
├── CLAUDE.md                           # Context for Claude Code
│
├── docs/                               # 2815 markdown files, ~2.9M words
│   ├── 01-svyazi/                     # Svyazi 2.0 architecture (16 files)
│   ├── 02-anthropic-vacancies/        # Career analysis (357 files)
│   ├── 03-technology-combinations/    # Tech synergies (7 files)
│   ├── 04-ai-collaborations/          # OSS ensembles (17 files)
│   ├── 05-habr-projects/              # Habr analysis (66 files)
│   │   ├── memory/                    # Agent memory systems
│   │   └── knowledge/                 # Knowledge management
│   ├── svyazi-2-0/                    # Alt representation (59 files)
│   ├── nautilus/                      # Protocol design (255 files)
│   ├── lorenzo-agent/                 # Agent system prompt (62 files)
│   ├── anthropic-vacancies/           # Career clusters (111 files)
│   ├── ai-collaborations/             # Collab analysis (30 files)
│   ├── habr-unique-projects/          # Project details (56 files)
│   ├── contacts/                      # Author profiles (32 files)
│   ├── templates/                     # Doc templates (23 files)
│   ├── glossary/                      # Cross-linked vocabulary
│   ├── obsidian/                      # Obsidian export (524 files)
│   ├── rfcs/                          # RFC system (3 accepted)
│   └── [100+ auto-generated reports]
│
├── docs-toolkit/                       # Python framework v0.3.0
│   ├── docstoolkit/                   # 489 modules
│   ├── tests/                         # 546 test files
│   ├── README.md                      # Package overview
│   ├── DEVELOPMENT_STATUS.md          # Phase details
│   └── pyproject.toml                 # PEP 621 config
│
├── scripts/                            # 187 batch processing scripts
│   ├── improve_run_all.py             # Orchestrator
│   ├── improve_*.py                   # 24 script groups
│   ├── mcp_server.py                  # MCP integration
│   ├── gateway.py                     # HTTP API (FastAPI)
│   ├── review_queue.py                # Streamlit UI
│   └── [utilities, embeddings, search]
│
├── tests/                              # 199 unit tests for root scripts
├── .claude/skills/                     # 28 Claude skills
└── .github/workflows/                  # CI/CD (5 jobs)
```

### Key Components

**CardEnvelope System**
- Unified representation for all content (projects, findings, decisions)
- Lifecycle: raw → normalized → approved → promoted
- Payload: title, summary (300ch), body (800w), tags, projects, metadata
- RFC-0001: Formal specification

**RFC System** (Request for Comments)
- 3 accepted RFCs (card envelope, memory policy, MCP write-back)
- Draft → Proposed → Accepted/Rejected/Superseded
- Full audit trail in `docs/rfcs/`

**Semantic Search**
- TF-IDF with min_df=2 fallback (pure Python, no external deps)
- Sentence-Transformers integration (optional, for neural embeddings)
- PageRank boost in hybrid search
- Multi-query decomposition with RRF merging

**MCP Tools** (Claude Desktop Integration)
| Tool | Purpose |
|------|---------|
| `add_card` | Create new card in database |
| `update_card_state` | Transition card through lifecycle |
| `propose_integration` | Generate partnership proposals |
| `list_cards` | Query with filters |
| `decay_card` | Mark stale content |
| `restore_card` | Recover decayed content |
| + 9 read-only tools | Search, graph, contacts, etc. |

---

## 🛠️ Core Workflows

### 1. Quick Report Generation

```bash
# Generate key reports in one run
python scripts/improve_run_all.py --group reports

# Individual report generation
python scripts/improve_health.py              # Repository health (87/100)
python scripts/improve_metrics.py             # Quality metrics (71.1/100)
python scripts/improve_scoring.py             # Go/No-Go score (96)
python scripts/improve_progress.py            # MVP progress tracking
python scripts/improve_topics.py              # TF-IDF topic model (8 clusters)
python scripts/improve_tech_radar.py          # ADOPT/TRIAL/ASSESS/HOLD
```

### 2. Quality Assurance

```bash
# Check and fix common issues
python scripts/improve_run_all.py --group quality

# Or individually
python scripts/improve_spellcheck.py --dry-run      # Find typos
python scripts/improve_spellcheck.py --fix          # Auto-correct
python scripts/improve_readability_v2.py            # Flesch-Kincaid score
python scripts/improve_link_preview.py              # Check external URLs
python scripts/improve_heading_audit.py             # Structure validation
```

### 3. Content Analysis

```bash
# Deep NLP analysis
python scripts/improve_run_all.py --group deeptext

# Or specifically
python scripts/improve_auto_toc.py --apply          # Auto-generate TOCs
python scripts/improve_abstract.py --apply          # Create abstracts
python scripts/improve_named_entity_index.py        # Extract entities (projects, people)
python scripts/improve_concept_graph.py             # Build semantic graph
python scripts/improve_passage_retrieval.py --index # Index paragraphs for RAG
python scripts/improve_chunk_semantic.py            # Create JSONL chunks
```

### 4. Semantic Search

```bash
# Multiple search modes
python scripts/improve_semantic_search.py \
  --query "агент с памятью консолидация" \
  --mode hybrid

python scripts/improve_graph_search.py \
  --query "RAG retrieval" \
  --hops 2 --top 15

python scripts/improve_multi_query.py \
  --query "агент память MCP SQLite" \
  --decompose --eval
```

### 5. Card Lifecycle Management

```bash
# Promote raw cards through lifecycle
python scripts/improve_auto_summarize.py --apply         # Inject summaries
python scripts/improve_progressive_summarize.py --apply  # Second pass
python scripts/improve_summary_extender.py --apply       # Third pass
python scripts/improve_card_promote.py --apply           # Promote workflow
python scripts/improve_proposal_gen.py --apply --top 25  # Generate proposals
python scripts/improve_bulk_decay.py --apply             # Archive stale content
```

### 6. GitHub Integration

```bash
# Monitor author activity
python scripts/improve_github_tracker.py --dry-run --days 30
python scripts/improve_github_tracker.py --apply

# Track RFC decisions
python scripts/improve_rfc_tracker.py
python scripts/improve_rfc_tracker.py --new "Title" --author "nick"
python scripts/improve_rfc_tracker.py --status RFC-0002 Accepted

# CI/CD pipeline
python scripts/improve_ci_config.py              # Setup .github/workflows/
python scripts/improve_github_issues.py          # Export tasks
python scripts/improve_dependabot.py             # Manage dependencies
```

### 7. Export & Sharing

```bash
# Export to multiple formats
python scripts/improve_obsidian.py               # Obsidian vault
python scripts/improve_epub.py --section 01-svyazi  # EPUB
python scripts/improve_rss.py                   # RSS/Atom feed
python scripts/improve_confluence.py            # Confluence markup
python scripts/improve_export_html.py           # Static HTML site
python scripts/improve_export_json.py           # Structured JSON
```

---

## 🔍 Use Cases

### For Researchers: Svyazi 2.0 Architecture
```bash
# Navigate to main spec
cd docs/01-svyazi/
cat README.md                # Quick overview
cat PROTOTYPE_SPEC.md        # Full specification
cat DECISIONS.md             # Key decisions
grep -r "CardIndex" .       # Find component mentions
```

### For Job Seekers: Anthropic Career Analysis
```bash
# Explore 436 job postings in 12 clusters
cd docs/02-anthropic-vacancies/
cat profile-mapping/README.md        # Career paths
cat *.md                             # Cluster analysis
grep "Research Scientist" *.md       # Find matching roles
```

### For Developers: Habr Project Integration
```bash
# Study 22 analyzed projects
cd docs/05-habr-projects/
cat memory/agent-memory-mcp.md       # MCP integration pattern
cat knowledge/agentfs.md             # Filesystem abstraction
# Contact author for collaboration
cat ../../docs/contacts/VitaliySemenov.md
```

### For AI Teams: Proposal Finder
```bash
# Discover collaboration opportunities
python scripts/improve_collab_finder.py --query "агент память консолидация"

# Browse generated proposals
grep -l "AgentFS\|Knowledge-Space\|MCP" docs/04-ai-collaborations/*.md

# View author contacts
cat docs/contacts/*.md | grep -A5 "kksudo\|spbmolot"
```

---

## 📡 HTTP Gateway API

### Endpoints

```
GET  /api/health
     → Liveness probe

POST /api/ask
     → Semantic search
     Body: {"query": "...", "top_k": 5, "mode": "hybrid"}
     Response: [{id, score, title, summary, path}, ...]

POST /api/cards
     → Add new card
     Body: {title, content, section, tags}
     Response: {card_id, state, path}

PUT  /api/cards/{card_id}
     → Update card state
     Body: {state: "normalized"|"approved"}

GET  /api/graph
     → Retrieve knowledge graph
     Response: {nodes: [...], edges: [...]}

GET  /v1/models
     → OpenAI API compatibility
```

### Example: OpenAI Client Integration

```python
from openai import OpenAI

client = OpenAI(
    api_key="unused",
    base_url="http://localhost:8083/v1"
)

response = client.chat.completions.create(
    model="lorenzo-gateway",
    messages=[
        {"role": "user", "content": "Find projects with agent memory"}
    ]
)
print(response.choices[0].message.content)
```

---

## 🧠 Development Phases (15 Completed)

| Phase | Milestone | Status | Artifacts |
|-------|-----------|--------|-----------|
| 0 | Vertical slice | ✅ | 1632 cards, CardEnvelope contract, MCP 11 tools |
| 1 | Retrieval loop | ✅ | BM25 + TF-IDF hybrid search, Review Queue UI |
| 2 | Consolidation | ✅ | Lifecycle promotion (1005 approved, 109 normalized) |
| 3 | Collaboration finder | ✅ | 9 rich project files, 23 proposals, 9 contacts |
| 4 | Gateway & enrichment | ✅ | FastAPI, OpenAI API, write-back, dedup |
| 5 | RFC & semantic layer | ✅ | 3 RFC accepted, ST+TF-IDF, 15 MCP tools |
| 6 | Autonomous intelligence | ✅ | Decay/restore, audit trail, watcher rules |
| 7 | Production hardening | ✅ | Rate limiting, JSONL audit, 410 candidates |
| 8 | Auto-summarize | ✅ | 410 cards, promote rate 62→69% |
| 9 | Progressive summarize | ✅ | 335 cards, promote rate 69→95.7%, SSE |
| 10 | Summary extender | ✅ | 713 cards, 1005 approved, 98.7% promote |
| 11 | Knowledge graph | ✅ | 18458 edges, PageRank, skill metrics |
| 12 | PageRank-boosted search | ✅ | Graph search, neighbourhood BFS |
| 13 | ANN index | ✅ | 0ms warm, query analytics, hot cards |
| 14 | Search boost | ✅ | Title matching, weekly digest, contacts |
| 15 | CI quality gate | ✅ | Multi-query, feedback loop, gap detection |

---

## 🧪 Testing

```bash
# Unit tests for root scripts
pytest tests/ -v

# Integration tests
python scripts/improve_run_all.py --group tests

# MCP server tests
python scripts/improve_mcp_test.py

# CI/CD smoke tests
.github/workflows/test.yml (runs in GitHub Actions)
```

---

## 🔄 Contributing

### Adding a New Script

1. Create `scripts/improve_my_feature.py` with:
   - Main processing logic
   - `--dry-run` flag for preview
   - `--apply` flag for execution
   - Integration with `improve_run_all.py`

2. Add to group in `improve_run_all.py`:
   ```python
   SCRIPT_GROUPS = {
       "my-group": ["improve_my_feature.py"]
   }
   ```

3. Add documentation in CLAUDE.md

4. Commit and push

### Updating Knowledge Base

1. Add/edit markdown files in `docs/`
2. Run quality checks:
   ```bash
   python scripts/improve_run_all.py --group quality
   ```
3. Generate reports:
   ```bash
   python scripts/improve_run_all.py --group reports
   ```
4. Commit with message describing changes

### RFC Process

1. Create `docs/rfcs/RFC-NNNN-{slug}.md`
2. Use template from `docs/rfcs/`
3. Set status to `Draft`
4. Propose via GitHub issue
5. Track status updates with `improve_rfc_tracker.py`

---

## 🐛 Troubleshooting

### Gateway Fails to Start
```bash
# Check port availability
lsof -i :8083

# Try different port
python scripts/gateway.py --port 9000

# Debug output
python -u scripts/gateway.py 2>&1 | head -50
```

### Search Returns No Results
```bash
# Rebuild index
python scripts/improve_embedding_index.py --index

# Check index exists
ls -lh docs/semantic_index.json

# Verify query
python scripts/improve_semantic_search.py --query "test" --json
```

### Scripts Fail with Import Errors
```bash
# Install framework
pip install -e docs-toolkit/

# Verify installation
python -c "import docstoolkit; print(docstoolkit.__version__)"
```

### MCP Server Not Connecting
```bash
# Test stdio mode
python scripts/mcp_server.py <<< '{"jsonrpc":"2.0","id":1,"method":"resources/list","params":{}}'

# Check Claude Desktop config
cat ~/.claude/claude_desktop_config.json
```

---

## 📚 Additional Resources

### Documentation
- **CLAUDE.md**: Full context for Claude Code (this file extended)
- **docs/PROGRESS.md**: MVP progress tracking
- **docs/PROTOTYPE_SPEC.md**: Svyazi 2.0 specification (4 contracts, 4 iterations)
- **docs/DECISIONS.md**: Architectural decisions
- **docs-toolkit/README.md**: Framework documentation

### Key References
- [Svyazi 2.0 Architecture](docs/01-svyazi/)
- [Habr Project Analysis](docs/05-habr-projects/)
- [RFC System](docs/rfcs/)
- [Contact Directory](docs/contacts/)

### External Links
- **GitHub**: https://github.com/svend4/lorenzo
- **Habr Articles**: Various projects referenced in docs/

---

## 📄 License

**GNU Affero General Public License v3 (AGPL-3.0)**

Free to use, modify, and distribute. If you build services on top of Lorenzo and distribute them, you must share your modifications under the same license.

---

## 🤝 Support & Community

- **Issues**: Report bugs via GitHub Issues
- **Discussions**: Share ideas and research
- **Contributions**: Pull requests welcome
- **Contact**: See `docs/contacts/` for author information

---

**Last Updated**: May 2026  
**Version**: v0.3.0 (docs-toolkit)  
**MVP Status**: 64% complete (7/11 milestones)  
**Go/No-Go**: 96 🟢

*Lorenzo: Research, automation, and community intelligence for Svyazi 2.0.*
