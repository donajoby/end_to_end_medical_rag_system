# end_to_end_medical_rag_system
A RAG-based Medical Guideline Assistant that provides grounded information using only trusted medical guidelines.

The focus of this project is mainly to help people who do self diagnosis of diseases using random internet resources. This system will give information from grounded resources based on MOHFW and WHO guidelines published officially.

End to End Workflow of the Project
1. Scope and Design
   Define the strict boundaries:
   Limit the domain to WHO and MOHFW information.
   Avoid random clinical notes, patient data and general research papers.
   Define allowed and forbidden o/p s:
   Provide summaries from mentioned official guidelines
   Stricly forbid personal medical advices, guess the diagnosis, prescribe doses and treatments etc.
   Implement a refusal policy:
   Refuse queries which are out of the scopus of the guidelines or personal medical advices.
2. Data Curation and Ingestion Pipeline
   Source selection: Identify official URLs and datasets (e.g., MOHFW guidelines). Record metadata including source,     title, version/date, and license.
   Preprocessing: Convert PDFs/HTML to text. Split into logical chunks (e.g., 200–400 tokens) and attach metadata        (source, doc_id, section, version).
   Embedding and indexing: Use a high-quality embedding model. Store vectors in a database with metadata filters.        Implement hybrid search (BM25 + dense) for better recall.
   Versioning and governance: Maintain a manifest of index versions and plan for periodic re-ingestion.
3. Query Processing and Retrieval with Confidence
   Input guardrails: Detect out-of-scope intents (personalized advice, emergency/crisis). Short-circuit these to a       refusal message without retrieval.
   Query rewriting: Normalize medical terms to guideline terminology and expand abbreviations conservatively.
   Retrieval: Perform top-k retrieval (k=5–10) from the vector database. Filter by metadata for relevant versions.
   Re-ranking and confidence scoring: Use a cross-encoder reranker to score (query, chunk) pairs. Set a refusal          threshold based on top-1 scores; if below the threshold, refuse.
   Refusal gate: If confidence is insufficient, return a standardized refusal: “I don’t have enough information in       the guidelines to answer this.”
   
   
