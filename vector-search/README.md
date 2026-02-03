# Vector Search Layer

## Purpose
- Semantic search for posts and ayah-based topic extraction.
- Supports smart tagging and Q&A retrieval with citations.

## Recommended Stack
- PostgreSQL + pgvector or dedicated vector DB.
- Snapshot-based backups and replication.

## Safety Rules
- No direct answer generation; retrieval-only.
- Require citations for any AI summarization.
