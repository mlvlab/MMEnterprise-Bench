---
pretty_name: MMEnterprise-Bench baselines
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
  - model-outputs
  - llm-as-a-judge
size_categories:
  - 10K<n<100K
configs:
  - config_name: default
    data_files:
      - split: train
        path: "predictions/*/*.jsonl"
---

# MMEnterprise-Bench baselines

Answers and judge decisions behind the paper's results: 10 models × 2 retrievers (2B / 8B) × k = 10 / 50 / 100 × 1,613 questions = 96,780 graded answers. Tables can be recomputed without an API key.

[Paper](https://arxiv.org/abs/2610.27911) · [Code](https://github.com/mlvlab/MMEnterprise-Bench) · [Project page](https://mlvlab.github.io/MMEnterprise-Bench/) · [Leaderboard](https://huggingface.co/spaces/MMEnterprise-Bench/leaderboard) · [Benchmark data](https://huggingface.co/datasets/MMEnterprise-Bench/MMEnterprise-Bench)

```text
predictions/<model>/<retriever>_k<k>.jsonl   # 60 files, e.g. predictions/sol/2b_k10.jsonl
metrics.json                                 # counts and accuracy per condition
```

Each line: `id`, `answer`, `correct`, `judge_reason`, `status`, `model`, `retriever`, `k`. 50 InternVL3.5-8B cells exceeded its context limit (`status: unsupported`) and count as incorrect.

```bash
hf download MMEnterprise-Bench/baselines --repo-type dataset --local-dir baselines
mmeb score baselines/predictions/sol/2b_k10.jsonl --pre-judged   # re-aggregate, no judge calls
```

## Overall accuracy (%)

| Model | 2B k=10 | 8B k=10 | 2B k=50 | 8B k=50 | 2B k=100 | 8B k=100 |
|---|---|---|---|---|---|---|
| GPT-5.6 Sol | 52.6 | 53.8 | 68.0 | 70.0 | 75.9 | 77.2 |
| GPT-5.6 Luna | 51.3 | 52.2 | 65.8 | 66.9 | 69.9 | 71.2 |
| Gemini 3.8 Flash | 47.6 | 47.7 | 63.9 | 66.0 | 72.5 | 72.5 |
| Gemini 3.1 Pro | 45.9 | 47.7 | 62.5 | 63.1 | 68.7 | 70.3 |
| Qwen3.5-27B | 38.6 | 38.3 | 50.3 | 51.8 | 56.2 | 56.5 |
| Qwen3.5-9B | 34.9 | 36.0 | 43.1 | 43.8 | 47.1 | 47.6 |
| Qwen3.5-4B | 36.0 | 36.8 | 43.8 | 45.7 | 46.9 | 46.6 |
| Qwen3.5-2B | 23.6 | 23.5 | 25.0 | 23.7 | 22.2 | 22.4 |
| InternVL3.5-8B | 32.7 | 34.7 | 36.6 | 38.0 | 36.2 | 37.6 |
| Kimi-VL-16B-A3B-Instruct | 22.6 | 23.3 | 23.1 | 23.1 | 23.6 | 22.9 |

Reader settings and prompts: [`configs/models.json`](https://github.com/mlvlab/MMEnterprise-Bench/blob/main/mmenterprise_bench/configs/models.json). Judge: GPT-5.6 Luna with [`judge_system.txt`](https://github.com/mlvlab/MMEnterprise-Bench/blob/main/mmenterprise_bench/prompts/judge_system.txt).

License: CC BY 4.0; model outputs are also subject to their providers' terms.
