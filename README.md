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
2. Data Curation and Ingestion pipeline 
   Source selection:
   Preprocessing:
   Embedding and indexing:
   Versioning and governance:
   
   
