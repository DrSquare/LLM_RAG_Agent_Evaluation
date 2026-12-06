# Repository guidance

This is a teaching-materials repository, not an application or evaluation service. `README.md` is its entry point: it connects the LLM/RAG/agent evaluation presentation with the sentence-embedding presentation and its executable Python notebook. The evaluation deck explains metrics and preference measurement; the notebook implements only the embedding demonstrations, not the RAG or agent evaluation frameworks discussed in the slides.

`261206.LLM_RAG_Agent_Evaluation.pptx` is the editable evaluation presentation, with a corresponding PDF for reading. `Semantic_Sentence_Embedding.pdf` supplies the conceptual context for `Sentence_Embeddings_Share_vF.ipynb`. Keep presentation descriptions grounded in the actual slides, and distinguish toy demonstrations from measured benchmark results. The README also maintains external evaluation references; retain relevant references when updating descriptions.

## Notebook execution

The notebook records a Python 3 kernel with Python 3.10.11. Its third-party imports are NumPy, scikit-learn, sentence-transformers, and Matplotlib; `random` is from the standard library. For a local Jupyter setup, use:

```powershell
python -m pip install notebook numpy scikit-learn sentence-transformers matplotlib
python -m notebook Sentence_Embeddings_Share_vF.ipynb
```

Select the matching kernel and run cells in order. SentenceTransformer uses `all-MiniLM-L6-v2` by default, downloading model weights on first use unless cached. Query similarity constructs a model inside each function call, so the query-pair loop repeats model initialization.

For a focused manual check of embedding similarity, run the import cell, the `calculate_query_similarity` definition, and the "Toyota" / "Toyota Camry" example cell. For edit-distance checks, run the import cell and the definitions of `edit_distance` and `edit_distance_query_similarity`, then the query-pair loop for edit distance. The examples print scores and decisions; they do not contain assertions.

The final code cell performs the entire clustering demonstration, including embedding generation and plotting. Both `if __name__ == "__main__"` blocks execute in a normal notebook kernel. It generates 20,000 attributes by default, so avoid running it for a query-similarity-only change. For a smaller manual clustering check, reduce the call's sample count while keeping it above the default t-SNE perplexity of 30. Use the printed cluster assignments and scatter plot to inspect results.

## Content and code conventions

- Keep the notebook's two cases distinct: query reformulation compares embedding cosine similarity with normalized Levenshtein distance; attribute clustering uses embeddings followed by KMeans and t-SNE. The second case depends on the shared imports at the beginning.
- Preserve the query functions' `(similarity, is_reformulation)` usage for nonempty queries and the inclusive `similarity >= threshold` decision, with a default threshold of `0.6`. The edit-distance function currently returns a scalar for two empty strings despite returning tuples otherwise; account for this existing inconsistency when changing it or documenting its behavior.
- Clustering L2-normalizes embeddings before fitting KMeans. This is Euclidean KMeans on normalized vectors, not a separate cosine-distance implementation. t-SNE receives the original embeddings for visualization.
- KMeans and t-SNE use `random_state=42`, but synthetic attribute generation uses unseeded Python `random`. Do not describe the full clustering example as deterministic.
- Keep explanations and runnable examples together in the `.ipynb` file. Preserve its Python kernel metadata and markdown/code cell order when editing notebook JSON; downstream cells reuse functions and variables from earlier cells.
- When changing the evaluation presentation, update its PDF export alongside the PowerPoint. Use relative Markdown links for repository artifacts in `README.md` and update those links when dated filenames change.
- Contributions are presentation or notebook updates submitted through pull requests. Describe the changed material or demonstration, following the README's contribution guidance.
