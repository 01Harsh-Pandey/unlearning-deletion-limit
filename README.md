# How Many Records Can a Language Model Unlearn? Gradient Ascent Collapses at a Count, Not a Ratio

<p align="left">
  <a href="https://p20260809.substack.com"><img alt="Blog" src="https://img.shields.io/badge/blog-Substack-orange"></a>
  <a href="paper/"><img alt="Paper" src="https://img.shields.io/badge/paper-coming%20soon-lightgrey"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

This repository accompanies our study of **how much a language model loses of what it should keep as it is asked to
forget more and more facts**.

We fine-tune models on TOFU (4,000 question-answer facts about 200 invented authors), unlearn growing deletion requests
with gradient ascent and four retain-protecting methods, stop every run at the point where the forgotten facts are as
unlikely as for a model retrained without them (the *gold model*), and count how many of 130 untouched *audit* facts
are lost.

## Key findings

| | Qwen2.5-1.5B | Llama-3.2-1B | Llama-3.2-3B | Llama-3.1-8B | MUSE-News |
|---|---|---|---|---|---|
| Deletion limit (half of the audit facts lost) | 102 facts | 89 facts | 101 facts | 131 facts | 25 articles |

- **Kept knowledge holds, then collapses.** Under gradient ascent, fewer than 10% of the audit facts are lost for the
  first 40–80 forgotten facts; the loss then climbs to almost 100% within a narrow range.
- **The limit is set by the number of facts, not their share of the data.** Halving the training data moves the
  limit by only 6% (a fixed-share rule predicts 50%); tripling the news data raises it by only 17%.
- **The collapsed model stays fluent.** Correct answers on kept facts fall from 83% to 26% between 20 and 100
  forgotten facts, while general knowledge (MMLU) stays within 3.7 points of the gold model.

## Repository layout

```
.
├── paper/   # paper (PDF and link), added at submission
├── code/    # training, unlearning and analysis code, added with the paper
├── LICENSE
└── README.md
```

## Status

The paper and code will be released here. Watch the repository to be notified.

## Citation

```bibtex
@misc{pandey2026deletionlimit,
  title  = {How Many Records Can a Language Model Unlearn? Gradient Ascent Collapses at a Count, Not a Ratio},
  author = {Pandey, Harsh and Sinha, Yash and Kumar, Dhruv},
  year   = {2026},
  note   = {Code: https://github.com/01Harsh-Pandey/unlearning-deletion-limit}
}
```

## Acknowledgements

We build on [TOFU](https://arxiv.org/abs/2401.06121), [MUSE](https://arxiv.org/abs/2407.06460),
[NPO](https://arxiv.org/abs/2404.05868) and [MMLU](https://arxiv.org/abs/2009.03300).

## License

Code is released under the [MIT License](LICENSE). Datasets keep their original licenses.
