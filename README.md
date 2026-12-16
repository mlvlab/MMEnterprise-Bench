<div align="center">

# MMEnterprise-Bench: Evaluating Enterprise Agents over Evolving Multimodal Records

<p>
  <a href="https://arxiv.org/abs/2610.27911"><img src="https://img.shields.io/badge/arXiv-2610.27911-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv"></a>
  <a href="https://mlvlab.github.io/MMEnterprise-Bench/"><img src="https://img.shields.io/badge/%F0%9F%8C%90%20Project-Page-2b4f9e?style=for-the-badge" alt="Project Page"></a>
  <a href="https://huggingface.co/datasets/MMEnterprise-Bench/MMEnterprise-Bench"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Dataset-ffce1c?style=for-the-badge" alt="Hugging Face Dataset"></a>
  <a href="https://huggingface.co/spaces/MMEnterprise-Bench/leaderboard"><img src="https://img.shields.io/badge/%F0%9F%8F%86%20Leaderboard-HF%20Space-6d28d9?style=for-the-badge" alt="Leaderboard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3da639?style=for-the-badge" alt="License"></a>
</p>

**[Seohyun Lee](https://www.seohyunleee.com/)<sup>1,\*</sup> &nbsp;
[Jongha Kim](https://jonghakim35.github.io/)<sup>2,\*</sup> &nbsp;
[Dohwan Ko](https://ikodoh.github.io/)<sup>2</sup> &nbsp;
[Ji Soo Lee](https://simplewhite9.github.io/)<sup>1</sup> &nbsp;
[Seoung Choi](https://choisw0823.github.io)<sup>1</sup> &nbsp;
Jayun Ku<sup>1</sup> &nbsp;
[Hyunwoo J. Kim](https://www.hyunwoojkim.com/home)<sup>1,&dagger;</sup>**

<sup>1</sup> KAIST &nbsp;&nbsp; <sup>2</sup> Korea University &nbsp;&nbsp;
<sub>(\* equal contribution &nbsp; &dagger; corresponding author)</sub>

<br>

<a href="https://mlvlab.github.io/MMEnterprise-Bench/#video">
  <img src="docs/static/figures/teaser_preview.gif" width="80%" alt="Preview of the MMEnterprise-Bench teaser video">
</a>

<p>
  <a href="https://mlvlab.github.io/MMEnterprise-Bench/#video"><strong>▶ Watch the teaser video (2:23)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://mlvlab.github.io/MMEnterprise-Bench/static/videos/mmenterprise-bench-teaser.mp4">Direct MP4</a>
</p>

</div>

MMEnterprise-Bench is a QA benchmark over simulated company workspaces (Slack, email, Notion, meeting notes, slides, PDF pages, charts) whose records are **revised and contradicted over time**. It tests evidence reasoning, cross-source and temporal conflict resolution, and unanswerability.

**1,613 questions · 30 projects · 7,140 records (1,415 visual) · 8 tasks**

## News

- **[Dec 16, 2026]** Dataset, toolkit, generation pipeline and [leaderboard](https://huggingface.co/spaces/MMEnterprise-Bench/leaderboard) released.
- **[Oct 21, 2026]** Paper on [arXiv](https://arxiv.org/abs/2610.27911).

## Quick start

```bash
git clone https://github.com/mlvlab/MMEnterprise-Bench.git && cd MMEnterprise-Bench
pip install -e .
mmeb download                                                      # data -> data/MMEnterprise-Bench
mmeb export-contexts --retriever 2b --k 10 --output contexts.jsonl # optional: the paper's retrieved records
# run your agent -> predictions.jsonl, one {"id": ..., "answer": ...} per line
mmeb score predictions.jsonl --output outputs/my_agent             # LLM judge, needs OPENAI_API_KEY
```

Agent templates: [`examples/`](examples). Other judges, formats and options: [EVALUATION.md](EVALUATION.md). Submit `metrics.json` to the [leaderboard](https://huggingface.co/spaces/MMEnterprise-Bench/leaderboard).

Also: paper baselines `mmeb run-baseline` ([outputs](https://huggingface.co/datasets/MMEnterprise-Bench/baselines)) · new projects `./run_project.bash` ([pipeline](data_generation_pipeline/README.md)) · data schema [data/SCHEMA.md](data/SCHEMA.md).

## Results

Accuracy (%), 2B retriever, k = 10. More settings on the [project page](https://mlvlab.github.io/MMEnterprise-Bench/) and [leaderboard](https://huggingface.co/spaces/MMEnterprise-Bench/leaderboard).

| Model | Extr. | Attr. | Comp. | Cmpr. | Interp. | Cross | Temp. | Unans. | **Overall** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT-5.6 Sol | 67.5 | 61.3 | 58.1 | 47.2 | 58.6 | 36.3 | 32.5 | 65.5 | **52.6** |
| GPT-5.6 Luna | 66.4 | 57.5 | 55.5 | 44.8 | 58.2 | 35.4 | 33.5 | 63.2 | 51.3 |
| Gemini 3.8 Flash | 67.9 | 52.5 | 54.2 | 44.3 | 34.5 | 28.8 | 30.2 | 87.4 | 47.6 |
| Gemini 3.1 Pro | 66.8 | 58.8 | 54.8 | 42.5 | 30.6 | 27.4 | 28.8 | 74.7 | 45.9 |
| Qwen3.5-27B | 63.1 | 52.5 | 37.7 | 33.5 | 28.9 | 22.6 | 20.3 | 75.9 | 38.6 |
| Qwen3.5-9B | 60.1 | 40.0 | 36.5 | 25.9 | 27.2 | 14.2 | 21.2 | 73.6 | 34.9 |
| Qwen3.5-4B | 62.7 | 40.0 | 37.4 | 31.1 | 28.4 | 19.8 | 19.8 | 55.2 | 36.0 |
| Qwen3.5-2B | 58.6 | 20.0 | 21.9 | 17.9 | 12.9 | 12.7 | 13.2 | 19.5 | 23.6 |
| InternVL3.5-8B | 63.4 | 51.3 | 31.9 | 23.1 | 27.2 | 15.6 | 19.3 | 36.8 | 32.7 |
| Kimi-VL-16B-A3B-Instruct | 56.3 | 40.0 | 14.5 | 16.0 | 16.4 | 11.8 | 14.2 | 10.3 | 22.6 |

## License

Code: [MIT](LICENSE). Annotations and simulated records: CC BY 4.0; embedded figures keep the rights of their source documents.
