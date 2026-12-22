# Module 4 — Memory and knowledge systems

## Memory types
- Short-term/working memory: state needed during the current task.
- Episodic memory: records of past events or interactions.
- Semantic memory: durable facts or knowledge.
- Procedural memory: reusable ways to perform tasks.

Memory needs a purpose, scope, retention policy, access control and deletion strategy. Do not store credentials or unnecessary sensitive information.

## RAG pipeline
1. Ingest trusted documents and metadata.
2. Split content into useful chunks.
3. Generate embeddings.
4. Retrieve candidate chunks for a query.
5. Optionally rerank candidates.
6. Pass relevant evidence to the model.
7. Ground claims in retrieved context and disclose uncertainty.

## Metrics
- Precision: proportion of retrieved items that are relevant.
- Recall: proportion of relevant items that were retrieved.
- Faithfulness/grounding: whether generated claims are supported by evidence.

## Revision prompts
- How is episodic memory different from semantic memory?
- Why do chunk size and metadata matter?
- What should an agent do when retrieved documents conflict?
