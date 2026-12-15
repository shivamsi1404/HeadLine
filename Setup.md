# Headline: Workflow

> Headline is the upgraded version of my earlier RSS feed aggregator, [LetsGo-](https://github.com/shivamsi1404/LetsGo-).

This document describes how data moves through the system, stage by stage. It covers the pipeline only: no motivation, no feature pitch.

## 1. High-Level Flow

```
Sources ─► Fetch ─► Clean ─► Dedupe ─► Chunk ─► Embed ─► Store
                                                          │
            ┌─────────────────────────────────────────────┤
            ▼                  ▼                  ▼        ▼
        Cluster            Trend detect         Ask flow   Feedback
        stories            (velocity)           (RAG Q&A)  (interests)
            │                  │                  │        │
            ▼                  ▼                  ▼        │
        Digest generation ◄── Rank & personalize ◄─────────┘
            │
            ▼
        Delivery (CLI / web / Telegram / email)
```

## 2. Ingestion Workflow (runs on a schedule)

1. **Scheduler** triggers a fetch job per source (cron or background queue).
2. **Fetch**: pull RSS/API feeds; respect ETag / Last-Modified and per-source rate limits.
3. **Parse**: normalize every item to one schema: `id, source, url, title, published_at, body`.
4. **Clean**: strip HTML, boilerplate, tracking params; normalize whitespace and encoding.
5. **Dedupe**:
   - exact: hash of canonical URL;
   - near-duplicate: hash of normalized title/body, then embedding similarity.
6. **Chunk**: split body into overlapping chunks, keeping `article_id` and `position`.
7. **Embed**: generate a vector per chunk (batched).
8. **Store**: write article metadata, chunks, and vectors; mark job success or failure.
9. **Retry**: failed items go back to the queue with backoff; after N attempts they move to a dead-letter list.

## 3. Story Clustering Workflow (after each ingestion run)

1. Take chunks/articles from the last time window.
2. Compare embeddings by cosine similarity.
3. Group items above the similarity threshold into a **story cluster**.
4. Merge each new item into an existing open cluster when it matches, otherwise start a new one.
5. Record per cluster: member articles, sources, first seen, last updated.

## 4. Daily Digest Workflow

1. Select the day's clusters.
2. **Rank** by importance (source count, recency, size) combined with the personalization score.
3. Reserve a few slots for top global stories regardless of interests.
4. For each selected cluster:
   1. retrieve the best chunks from its articles;
   2. pass only those chunks to the LLM;
   3. generate a short post (what happened, why it matters, what is next);
   4. attach source links and publish times.
5. Validate: every claim in the post must trace to a retrieved chunk; drop or regenerate posts that do not.
6. Assemble the digest and hand it to delivery.

## 5. Trend Detection Workflow

1. Extract topics/entities from new articles.
2. Count mentions per topic per time bucket.
3. Compare today's count with the topic's rolling baseline (e.g. 7 days).
4. If the ratio crosses the spike threshold, flag the topic as trending.
5. Track flagged topics over time; expire them when activity returns to baseline.
6. Feed trending topics into the digest ranking and the "trending" view.

## 6. Ask Flow (RAG Q&A)

1. User asks a question.
2. Embed the query.
3. Retrieve top-k chunks by similarity, with a recency boost and optional date filter.
4. (Optional) rerank retrieved chunks.
5. Build a prompt from the question and the retrieved chunks only.
6. Generate an answer with inline citations.
7. If sources conflict or retrieval is weak, say so instead of guessing.
8. Return the answer plus source list.

## 7. Personalization Feedback Loop

1. User sets initial interest tags.
2. Each digest item can be rated (up/down), muted, or opened.
3. Feedback updates the interest profile (tag weights and/or a profile embedding).
4. The updated profile changes ranking and retrieval weighting in the next run.
5. Each item stores a short "why you are seeing this" reason.

## 8. Delivery Workflow

1. Scheduler triggers delivery at a set time each morning.
2. Render the digest for the target channel (CLI, web page, Telegram, email).
3. Send; log delivery status and retry on failure.

## 9. Evaluation Workflow

1. Maintain a small test set of questions with known relevant articles.
2. Run retrieval against it and record hit rate / recall@k.
3. Spot-check generated answers for citation accuracy and unsupported claims.
4. Re-run after any change to chunking, embeddings, thresholds, or prompts, and compare to the previous run.

## 10. Development Workflow (build order)

1. Ingestion: fetch, parse, store (no AI).
2. Dedupe and CLI output of today's articles.
3. Chunk, embed, and store vectors.
4. Clustering.
5. Digest generation with citations.
6. Scheduling and delivery.
7. Ask flow.
8. Trend detection.
9. Personalization.
10. Evaluation harness.

After each step: run it end to end, use the output yourself, and fix problems before moving on.