[README.md](https://github.com/user-attachments/files/36876719/README.md)
# Shapley Value Attribution of Information Retrieval Models

**An analysis from cooperative game theory**

Undergraduate thesis in Industrial Engineering, Universidad Nacional Mayor de San Marcos (UNMSM).

> **Status:** work in progress, early stage. There are no experimental results yet.

*Original title (Spanish): Atribución con valores de Shapley de modelos de recuperación de información: un análisis desde la teoría de juegos cooperativos.*

## Research question

In a hybrid retrieval system, how much does each retrieval model contribute to the final quality, and do the models complement or overlap with each other?

## Approach

Each retrieval model is treated as a player in a cooperative game. The Shapley value measures each player's average marginal contribution across all possible coalitions.

| Player | Type |
|---|---|
| BM25 | Lexical retrieval |
| OpenAI embeddings | Dense semantic retrieval |
| ColBERT | Late-interaction retrieval |

The three retrievers compete under the same conditions. A common reranker is applied as a fixed final stage and is not a player.

```
query ──> retrievers in coalition S ──> candidate set ──> shared reranker ──> ranked results
```

## Shapley value

For a set of players N and a value function v:

$$
\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!\,(|N|-|S|-1)!}{|N|!}\,\big[v(S \cup \{i\}) - v(S)\big]
$$

Here, v(S) is the retrieval quality obtained with the retrievers in coalition S. With three players there are eight coalitions, including the empty one.

## Data

Peruvian legal and regulatory texts.

## Roadmap

- [x] Define the players and the overall design
- [ ] Build the corpus
- [ ] Build the evaluation set (queries and relevance judgments)
- [ ] Choose the evaluation metrics and how candidates are combined
- [ ] Implement the three retrievers and the reranker
- [ ] Evaluate all coalitions and compute Shapley values
- [ ] Analyze synergy and redundancy between retrievers
- [ ] Write up results

Planned completion: March 2027.

## Author

Alexander
