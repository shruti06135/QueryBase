# QueryBase

A lightweight full-text search engine built in Python using an inverted index and BM25 ranking. QueryBase supports advanced query operations, persistent storage, and an HTTP API.

## Features

- **Inverted Index:** Efficiently indexes documents for full-text retrieval.
- **BM25 Ranking:** Ranks search results based on term relevance.
- **Query Processing:** Supports phrase, Boolean, fielded, prefix, and fuzzy queries.
- **Text Analysis:** Tokenization, stop-word removal, and stemming.
- **Persistent Storage:** Supports committing and reopening indexes, with crash recovery.
- **HTTP API:** Provides endpoints for document indexing, deletion, search, and statistics.
- **Python Client:** Includes a lightweight HTTP client using `urllib`.
- **CLI:** Supports indexing, searching, deleting documents, viewing statistics, and running the server.

## Tech Stack

- **Language:** Python 3.10+
- **Libraries:** Python Standard Library
- **Testing:** unittest

## Project Structure

```text
QueryBase/
├── querybase/
│   ├── analysis.py
│   ├── query.py
│   ├── scorer.py
│   ├── index.py
│   ├── store.py
│   ├── server.py
│   ├── client.py
│   └── cli.py
├── tests/
├── examples/
├── README.md
└── pyproject.toml
```

## Running the Project

Run the demonstration:

```bash
python examples/demo.py
```

Run the test suite:

```bash
python -m unittest discover -s tests -v
```

## Search Example

```python
from querybase import Index

idx = Index.create("./search_data")

idx.add_document(
    "1",
    {
        "title": "Introduction to Search Engines",
        "body": "A search engine uses an inverted index."
    }
)

idx.commit()

results = idx.search("search engine")

for hit in results:
    print(hit.doc_id, hit.score, hit.snippet)
```