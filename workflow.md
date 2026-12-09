# Workflow

## Indexing
1. Read markdown file.
2. Parse headers into a hierarchical node tree.
3. Attach content to nodes and split oversized leaf nodes.
4. Summarize leaf nodes and aggregate parent summaries.
5. Persist output JSON with a unique document ID and workspace metadata.

## Retrieval (single query, multi-doc)
1. Receive a query and a list of document IDs.
2. Call get_structure for each document ID.
3. Select the most relevant document(s).
4. Call get_content with the chosen line numbers.
5. Answer using only retrieved content and cite doc IDs and line numbers.

## Batch pipeline
1. Select sample group 1 to 5.
2. Index every markdown file in the sample folder.
3. Load queries from the test dataset for that sample.
4. Run each query independently across the indexed document set.
5. Save results to test dataset\results_sampleN.json.

## Tracing
- Indexing spans cover parsing, summarization, and output creation.
- Retrieval spans cover agent runs and tool calls.
- Traces are exported to Phoenix using OTLP HTTP.
