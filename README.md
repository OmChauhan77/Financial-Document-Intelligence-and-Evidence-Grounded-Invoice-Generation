# Vector-less RAG from scratch

Vector-less RAG pipeline that indexes markdown into hierarchical nodes, summarizes content, and answers queries by selecting document structures and line ranges without embeddings.

## Features
- Markdown to hierarchical JSON with line numbers and summaries.
- Workspace-based indexing with stable document IDs.
- Retrieval tools: structure-first, then line-level content lookup.
- Agno agent with OpenRouter for multi-doc selection and answering.
- Batch pipeline for running test datasets against sample folders.
- Phoenix tracing for indexing and retrieval spans.

## Setup
1. Create a virtual environment (optional).
2. Install dependencies:
   - agno
   - python-dotenv
   - opentelemetry-sdk
   - opentelemetry-exporter-otlp

## Configuration
Create or update .env with:
- OPENROUTER_API_KEY
- OPENROUTER_BASE_URL
- OPENROUTER_MODEL
- max_tokens_per_node
- PHOENIX_API_KEY
- PHOENIX_COLLECTOR_ENDPOINT

## Indexing
Index a single markdown file:
- python Indexing.py path\to\file.md

Output JSON is stored in the index workspace directory. Re-indexing is skipped for already indexed paths.

## Batch testing
Run for a sample group (1 to 5):
- python retrieval\batch_pipeline.py "sample 1"

Results are written to:
- test dataset\results_sampleN.json

## Retrieval
Retrieval uses two tools:
- get_structure(doc_id)
- get_content(doc_id, line_nos=[...])

Line-numbered content is returned as markdown with prefixes like:
1 | text
2 | 
3 | more text

## Tracing
Tracing is exported via OTLP HTTP to Phoenix. Spans are categorized as:
- agent.run
- tool.get_structure
- tool.get_content
- indexing.*

If tracing fails, confirm the Phoenix API key and endpoint.

## Evaluation Results

Final evaluated run: `test dataset\results_sample2.json` (20 queries across 3 documents).

**Overall accuracy: 19/20 = 95%**

### Confusion Metrics

| Metric | Count | Insight |
| --- | --- | --- |
| True Positives (Correctly Found/Calculated) | 13 | Masterful extraction of complex lists, specific clauses, and multi-step payment breakdowns (e.g., HDD works, Cathodic Protection, Gratings). |
| True Negatives (Correctly Abstained/Redirected) | 6 | Perfectly handled trick questions and absent data (e.g., Code 3 drawings, 4th coat painting, specific design software, missing penalty rates). |
| False Positives (Hallucinations) | 1 | (Q19) The system confidently provided an incorrect percentage (10%) that contradicted its own correct extraction from the previous query. |
| False Negatives (Missed Info) | 0 | The retrieval engine successfully surfaced the necessary context for all queries without dropping any available data. |

### Accuracy by Query Type

| Query Type | Correct | Total | Accuracy |
| --- | --- | --- | --- |
| Exact Retrieval | 1 | 1 | 100% |
| Semantic Retrieval | 2 | 2 | 100% |
| Negative Query Handling | 3 | 3 | 100% |
| Hallucination Resistance | 2 | 2 | 100% |
| Citation Quality | 4 | 4 | 100% |
| Confidence Calibration | 1 | 1 | 100% |
| Overall RAG System | 3 | 3 | 100% |
| Multi-hop Retrieval | 3 | 4 | 75% |
| **Overall** | **19** | **20** | **95%** |
