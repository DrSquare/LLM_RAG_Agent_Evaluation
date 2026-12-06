# LLM, RAG, and Agent Evaluation / Preference Measurement

Presentation materials by Minha Hwang on evaluating large language models (LLMs) and AI systems, with a Python notebook demonstrating sentence embeddings. The materials connect model-level metrics with human preference measurement, retrieval-augmented generation (RAG), and multi-step agent evaluation.

## Presentations and notebook

The 48-slide **LLM and Agent Evaluation and Preference Measurement** deck is available as a [PDF](261206.LLM_RAG_Agent_Evaluation.pdf) and an [editable PowerPoint](261206.LLM_RAG_Agent_Evaluation.pptx). It covers LLM and AI engineering fundamentals, including training stages, reasoning models, RAG, and agentic workflows. Evaluation topics include:

- Pre-training perplexity and post-training functional correctness, including pass@k.
- Reference-based similarity metrics, human preference measurement, and pairwise model comparisons.
- The RAG triad: context relevance, answer relevance, and faithfulness (groundedness).
- Agent tasks, graders, trials, outcomes, and goal-plan-action alignment.
- Offline evaluation, shadow deployment, and online A/B testing.

The [Sentence Embedding presentation](Semantic_Sentence_Embedding.pdf) introduces embedding models and their applications to semantic query reformulation and topic modeling. Its companion [Jupyter notebook](Sentence_Embeddings_Share_vF.ipynb) contains two demonstrations:

1. Compare cosine similarity from `all-MiniLM-L6-v2` embeddings with normalized Levenshtein edit-distance similarity. Examples include "Toyota" / "Toyota Camry" and "fast food" / "quick meal", using a reformulation threshold of `0.6`.
2. Encode 20,000 synthetic attribute names, normalize their embeddings for KMeans clustering into eight groups, and plot a two-dimensional t-SNE projection.

These are teaching examples using toy queries and generated attributes, rather than benchmark results on a production dataset.

## Run the notebook

Download the PDF files to read the presentations, or open the PowerPoint file in a compatible editor. To run the examples locally, use a Python 3 environment; the notebook records Python 3.10.11. Install the notebook interface and the libraries imported by its code:

```powershell
python -m pip install notebook numpy scikit-learn sentence-transformers matplotlib
python -m notebook Sentence_Embeddings_Share_vF.ipynb
```

Select the kernel for that environment and run cells from top to bottom. The first use of `SentenceTransformer('all-MiniLM-L6-v2')` downloads model weights, so internet access is required unless the model is already cached. The clustering example processes 20,000 embeddings and runs t-SNE; it takes longer than the query-pair examples.

To run a single query example, execute the import cell and the `calculate_query_similarity` definition, then run the "Toyota" / "Toyota Camry" example cell. For the edit-distance examples, also execute the cell defining `edit_distance` and `edit_distance_query_similarity`. Inspect the printed similarity scores and reformulation decisions. For a faster clustering experiment, reduce `n=20000` in the call to `generate_fake_attributes`, keeping the sample count above t-SNE's default perplexity of 30.

## Evaluation references and case studies

The following external resources supplement the presentations:

1. Chatbot Arena: [comparative evaluation](https://lmarena.ai/) and [leaderboard](https://lmarena.ai/?leaderboard), with related papers [2403.04132](https://arxiv.org/abs/2403.04132) and [2504.20879](https://arxiv.org/abs/2504.20879).
2. The Agent Company: [repository](https://github.com/TheAgentCompany/TheAgentCompany) and [leaderboard](https://the-agent-company.com/#/leaderboard) for agent evaluation in a simulated work environment.
3. Perplexity: [evaluating online LLMs](https://www.perplexity.ai/hub/blog/introducing-pplx-online-llms) and the [Toloka case study](https://toloka.ai/blog/perplexity-case/).
4. Microsoft Research: [LLM evaluation metric framework](https://www.microsoft.com/en-us/research/articles/how-to-evaluate-llms-a-complete-metric-framework/).
5. [Evaluating RAG systems](https://www.linkedin.com/pulse/evaluating-rag-systems-comprehensive-approach-assessing-kakkar-esm9c/): retrieval and generation performance.
6. [Evaluating large language models](https://www.linkedin.com/posts/minha-hwang-7440771_ai-llm-machinelearning-activity-7297997796480032769-zAva).
7. [Machine learning meets cognitive science](https://www.linkedin.com/posts/minha-hwang-7440771_tom-griffiths-on-using-machine-learning-and-activity-7296558609356701697-j2P9).
8. [NOLIMA: long-context evaluation beyond literal matching](https://www.linkedin.com/posts/minha-hwang-7440771_nolima-long-context-evaluation-beyond-activity-7295798550905425920-4Joh).
9. [LLM evaluation measurement scale options](https://www.linkedin.com/posts/minha-hwang-7440771_llm-evaluation-measurement-scale-options-activity-7295417284582330368-PXS-).
10. [Survey research in the AI era](https://www.linkedin.com/posts/minha-hwang-7440771_ai-humandata-alignment-activity-7292901672811405312-cjZf).
11. [LLM as a judge for search engine ranking relevance](https://www.linkedin.com/posts/minha-hwang-7440771_large-language-models-can-accurately-predict-activity-7287267842343813121-57is).
12. [Traditional and LLM-based search for consumer choice](https://www.linkedin.com/posts/minha-hwang-7440771_comparing-traditional-and-llm-based-search-activity-7287260733388529665-HmrK).
13. [Interpretable user satisfaction estimation for conversational systems](https://www.linkedin.com/posts/minha-hwang-7440771_240312388-activity-7281121918601121792-7rRh).

## Contributing and contact

Fork the repository and open a pull request with updated presentation materials or notebook examples. When updating the evaluation presentation, include the corresponding PDF and PowerPoint versions and update the README links if filenames change. Describe the content or example changes in the pull request.

For questions about the materials, open a GitHub issue or contact `minha.hwang@gmail.com`.
