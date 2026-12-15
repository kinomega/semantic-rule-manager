# Semantic Rule Manager

A conflict-aware rule management system for long-term AI collaborations. Automatically detects rule conflicts, performs semantic fusion, and maintains clean active rules while preserving complete history for auditability.

## 🎯 Problem

In long-term AI-human collaborations, rules evolve and sometimes conflict:

```
Dialogue 5:   "Always ask before creating files"
Dialogue 12:  "Ask for scripts, skip config files"
Dialogue 18:  "Ask for all files, including configs"
```

Traditional RAG systems retrieve all three and leave the LLM confused. **This system automatically resolves conflicts and keeps only the current valid rule.**

## 🏗️ Architecture

### Dual-Layer Storage

```
Layer 1: Complete Conversation History
chat-logs/conversation_log.md
├── All historical dialogues (including conflicts)
├── User original text preserved
└── Serves as audit trail

         ↓ AI-driven extraction & fusion ↓

Layer 2: Semantic Rule Library (Active Only)
chat-logs/rules_library.md
├── Current valid rules only
├── Auto-deduplicated & conflict-resolved
├── Semantically fused
└── Prioritized on startup
```

## 🤖 Conflict Resolution

When a new rule arrives, the system analyzes it against existing rules:

| Similarity | Conflict | Action | Example |
|-----------|----------|--------|---------|
| >80% | >80% | **Replace** | "Don't ask" vs "must ask" |
| >80% | <30% | **Merge** | "ask" + "explain why" |
| <50% | - | **Coexist** | "confirm" + "use UTF-8" |

### Resolution Flow

```
New rule arrives
    ↓
Time check: newer > older?
    ↓
Semantic analysis: similarity + conflict scores
    ↓
Decision: Replace / Merge / Coexist
    ↓
Update rules_library.md
    ↓
Preserve all original text in conversation_log.md
```

## 📝 Format

Each rule entry in rules_library.md contains:

```markdown
### Rule X: Title

- **ID**: RULE_XXX_001
- **Category**: ✅ Generic / 🔒 Personal / 🚫 Private
- **Source**: Dialogue N (YYYY-MM-DD)
- **Priority**: P0 (critical) / P1 (high) / P2 (medium)
- **Status**: Active / Deprecated
- **Content**: 
  - Detailed description
  - Trigger conditions
  - Exceptions
- **Original Quote**: "user exact text"
```

## 🔧 Usage

### Automatic (Recommended)

```bash
python scripts/rules_manager.py
```

This script:
1. Scans conversation_log.md for rule-related dialogues
2. Extracts rule content
3. Detects conflicts (time + semantics)
4. Auto-replaces/merges/coexists
5. Updates rules_library.md
6. Preserves conversation_log.md original text

### Manual

1. Open `rules_library.md`
2. Search for related rules
3. Decide: replace / merge / add new
4. Update timestamp and source reference
5. Leave `conversation_log.md` untouched

## 📦 Integration

### Directory Structure

```
project/
├── chat-logs/
│   ├── rules_library.md          # Rule library (new)
│   ├── conversation_log.md       # Full history (existing)
│   └── index.md                  # Quick index (existing)
├── scripts/
│   └── rules_manager.py          # Management script (new)
└── CLAUDE.md                      # Project config (update)
```

### Session Startup Checklist

Add to your CLAUDE.md:

```markdown
## AI Collaboration Workflow

### Session Startup

1. **Read rules library (highest priority)**
   - File: `chat-logs/rules_library.md`
   - Contains all current active rules
   
2. **Read conversation history**
   - File: `chat-logs/conversation_log.md`
   - Recent discussions and knowledge
```

## ✨ Benefits

- ✅ Prevents conflicting instructions
- ✅ Keeps rule library lean (faster to load)
- ✅ Maintains complete audit trail
- ✅ Scales to 100+ rules without confusion
- ✅ Automatic conflict detection + resolution

## 📊 Comparison

| Feature | Traditional RAG | This System |
|---------|-----------------|-------------|
| Conflict handling | ❌ Retrieves all | ✅ Resolves to 1 |
| History preservation | ⚠️ Partial | ✅ Complete |
| Update speed | ❌ Needs reindexing | ✅ Instant |
| Auditability | ⚠️ Black box | ✅ Transparent |
| Scalability | Good (1000+) | Good (100+) |

## 💡 When to Use

**Perfect for**:
- Personal AI assistants with evolving requirements
- Multi-agent systems with shared rules
- Living documentation that needs version control
- Long-running projects (months/years)

**Not ideal for**:
- One-off projects (overkill)
- Stable rules (keep it simple)
- When you prefer full flexibility

## 🔗 Related

- Pairs well with: [intelligent-memory-search](https://github.com/kinomega/intelligent-memory-search)
- License: MIT

---

**Version**: 1.0 | **Status**: ✅ Production Ready
