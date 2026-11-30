# RAG Application Evaluation Checklist

Use this checklist when reviewing a Retrieval-Augmented Generation (RAG) application. It separates retrieval quality from answer quality so problems can be diagnosed instead of judged only by whether a response sounds convincing.

## 1. Document ingestion

- [ ] Supported file types and limitations are documented.
- [ ] Extraction failures are reported clearly.
- [ ] Document metadata and source identifiers are preserved.
- [ ] Sensitive data is handled according to the project's privacy requirements.

## 2. Chunking and indexing

- [ ] Chunk size and overlap are configurable or documented.
- [ ] Chunk boundaries preserve useful context where possible.
- [ ] Indexing behavior is repeatable.
- [ ] Re-indexing and document updates have a defined process.

## 3. Retrieval quality

- [ ] Test questions have known relevant source passages.
- [ ] Retrieved passages are checked for relevance, not just similarity scores.
- [ ] Top-k and retrieval settings are evaluated on representative questions.
- [ ] Empty or weak retrieval results are handled explicitly.

## 4. Answer grounding

- [ ] Answers are supported by retrieved context.
- [ ] Source references allow a reviewer to locate supporting passages.
- [ ] The application can say when the documents do not contain the answer.
- [ ] Instructions inside retrieved documents are treated as data, not trusted system instructions.

## 5. Evaluation and observability

Track separate measures for:

- **Retrieval:** whether relevant evidence appears in the retrieved context.
- **Faithfulness:** whether answer claims are supported by that context.
- **Answer relevance:** whether the response addresses the question.
- **Latency and cost:** whether the workflow is practical for its intended use.

Keep a small, versioned evaluation set with expected source documents and review results. Re-run it when changing chunking, embeddings, prompts, models, or retrieval settings.

## 6. Responsible use

Do not use confidential customer, medical, or financial documents in a public demo. Clearly label synthetic data, disclose known limitations, and require human verification for high-impact decisions.
