# Headline vs. a Web-Search Chatbot

A chatbot with web search can answer "what's the news on X?" on demand. Headline solves a different problem: it keeps a continuous, structured picture of the news and brings it to you. This document explains the difference.

## The Core Difference

| | Web-search chatbot | Headline |
|---|---|---|
| **Trigger** | You ask, it searches | Runs on a schedule; the digest is ready before you ask |
| **Memory of the news** | None between queries; each answer starts from a fresh search | Persistent archive of articles, chunks, and vectors |
| **What you must know** | You must know what to ask | Surfaces what you did not know to ask about |
| **Data source** | Whatever a search engine returns at that moment | A curated, controlled set of feeds and APIs you chose |
| **Deduplication** | Often repeats the same story from many outlets | Clusters near-duplicates into one story with multiple sources |
| **Trends** | Cannot tell what is rising unless you ask | Measures topic velocity against a baseline and flags spikes |
| **History** | Weak on "how did this develop over time?" | Timeline view built from the stored archive |
| **Personalization** | Limited to the current chat | Persistent interest profile updated from your feedback |
| **Citations** | Varies; depends on the tool | Required for every claim; unsupported claims are dropped |
| **Source disagreement** | May blend conflicting reports into one answer | Flags conflicts between sources explicitly |
| **Measurability** | Hard to evaluate | Own evaluation set: retrieval recall, citation accuracy |
| **Cost / control** | Per-query search and generation | Ingest and embed once; reuse across digests and questions |

## Pull vs. Push

A chatbot is **pull**: nothing happens until you ask. Headline is **push plus pull**:

- **Push**: the daily digest and trend alerts arrive without a prompt.
- **Pull**: the "ask" feature answers questions over your own stored archive.

The problem Headline targets is not knowing what you are missing. A chatbot cannot fix that, because the user has to supply the question.

## Search Results vs. Maintained Knowledge

A chatbot rebuilds its understanding from scratch on every query. Headline maintains state:

- articles are stored, cleaned, chunked, and embedded once;
- stories are clustered and updated as new reports arrive;
- topic counts are tracked over time, which is what makes "trending" measurable;
- user feedback changes future ranking.

This state is what allows time-aware retrieval, timelines, and trend detection, none of which a stateless search call provides.

## Where a Chatbot Is Better

- **Breadth**: it can search the whole web, while Headline only covers its chosen sources.
- **Zero setup**: nothing to build, host, or maintain.
- **Ad hoc questions on any topic**, including ones outside your configured sources.

Headline is not meant to replace a chatbot for arbitrary questions. It is meant to be the layer that watches the news continuously and personally.

## Summary

> A web-search chatbot answers questions about the news. Headline watches the news, remembers it, and tells you what matters before you ask.