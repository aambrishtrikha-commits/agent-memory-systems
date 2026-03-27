# Agent Memory Systems

Short-term, long-term, episodic, and semantic memory architectures for persistent AI agents.

## Overview

### Memory Types

| Type | Duration | Storage | Use Case |
|------|----------|---------|----------|
| **Working** | Current turn | Context window | Active reasoning |
| **Short-term** | Current session | In-memory | Conversation continuity |
| **Episodic** | Across sessions | Vector DB | "Remember when we discussed..." |
| **Semantic** | Permanent | Knowledge graph | Facts, relationships, rules |
| **Procedural** | Permanent | Skill library | How to do recurring tasks |

### Memory Operations
- **Encode**: Convert experience → storable format
- **Consolidate**: Move important short-term → long-term
- **Retrieve**: Query memories by relevance + recency
- **Forget**: Decay irrelevant memories (prevent context pollution)
- **Update**: Modify memories when facts change (not append-only)

### Implementation: Entity-Relationship Memory
```typescript
interface Memory {
  entities: Map<string, Entity>;        // People, places, things
  relationships: Edge[];                 // How entities connect
  episodes: Episode[];                   // Timestamped interactions
  facts: Fact[];                         // Verified statements
  preferences: Preference[];             // User likes/dislikes
}
```

## Topics

`agent-memory` `vector-database` `knowledge-graph` `ai-agents` `persistent-memory` `rag`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
