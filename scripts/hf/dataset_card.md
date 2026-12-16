---
pretty_name: MMEnterprise-Bench
license: cc-by-4.0
language:
- en
task_categories:
- question-answering
tags:
- multimodal
- enterprise
- retrieval-augmented-generation
- temporal-reasoning
- conflict-resolution
- benchmark
size_categories:
- 1K<n<10K
configs:
- config_name: questions
  default: true
  data_files:
  - split: test
    path: parquet/questions/test-*.parquet
- config_name: corpus
  data_files:
  - split: test
    path: parquet/corpus/test-*.parquet
- config_name: retrieval_2b
  data_files:
  - split: test
    path: parquet/retrieval_2b/test-*.parquet
- config_name: retrieval_8b
  data_files:
  - split: test
    path: parquet/retrieval_8b/test-*.parquet
- config_name: projects
  data_files:
  - split: test
    path: parquet/projects/test-*.parquet
- config_name: seed_documents
  data_files:
  - split: test
    path: parquet/seed_documents/test-*.parquet
---

# MMEnterprise-Bench

QA over simulated company workspaces (Slack, email, Notion, meetings, slides, PDFs, charts) whose records are revised and contradicted over time. 1,613 questions · 30 projects · 7,140 records (1,415 visual) · 8 tasks.

[Paper](https://arxiv.org/abs/2610.27911) · [Code](https://github.com/mlvlab/MMEnterprise-Bench) · [Project page](https://mlvlab.github.io/MMEnterprise-Bench/) · [Leaderboard](https://huggingface.co/spaces/MMEnterprise-Bench/leaderboard)

```python
from datasets import load_dataset
questions = load_dataset("MMEnterprise-Bench/MMEnterprise-Bench", "questions", split="test")
corpus    = load_dataset("MMEnterprise-Bench/MMEnterprise-Bench", "corpus", split="test")
```

| config | rows | content |
| --- | ---: | --- |
| `questions` | 1,613 | question, reference answer, task, gold evidence |
| `corpus` | 7,140 | record text / image, timestamp |
| `retrieval_2b`, `retrieval_8b` | 1,613 | top-100 records per question (Qwen3-VL-Embedding) |
| `projects`, `seed_documents` | 30 | project metadata, source documents |

To evaluate an agent use the toolkit (`pip install git+https://github.com/mlvlab/MMEnterprise-Bench`, then `mmeb download` and `mmeb score`); see the [GitHub README](https://github.com/mlvlab/MMEnterprise-Bench).

License: CC BY 4.0 for annotations and simulated records; embedded figures keep the rights of their source documents (`seed_documents.json`).
