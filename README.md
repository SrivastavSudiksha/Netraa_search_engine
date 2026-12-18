# Netraa: Highly Performant Latency based Search Engine

Written from scratch search engine that crawls web pages, builds custom inverted index, ranks using **BM25 + PageRank** and responds with latencies sub millisecond.

## Features

- Asynchronous crawling (`asyncio` and `aiohttp`) with BFS frontier and robots.txt support
- Custom inverted index with tokenizing, stopword removal and stemming
- BM25 relevance score (`k1=1.5`, `b=0.75`)
- PageRank authority score on the basis of link graph (damping 0.85)
- Ranking hybridization: `0.8*bm25 + 0.2*pagerank`
- Web application as User Interface with dark and light modes and recent searches

## Architecture

![Architecture diagram](docs/architecture.png)

## Performance

Performance tests against 303 document corpus: average latencies is **0.11 ms**, 99th percentile latencies is **0.21 ms**, throughput is **9,478 QPS**.

## How to try out

```bash
git clone https://github.com/SrivastavSudiksha/Netraa.git
cd Netraa
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python rebuild.py
python indexer/pagerank.py
python ui/app.py
```

Open `http://127.0.0.1:5000`

## Future work

Sharding of index, FAISS semantic search, autocomplete, learning-to-rank, spell correction.
