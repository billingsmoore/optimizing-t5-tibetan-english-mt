# Optimizing T5 for Lightweight Tibetan-English Translation

Code and notebooks accompanying the preprint:

> Moore, J., & Lauren, P. (2025). *Optimizing T5 for Lightweight Tibetan-English Translation*. Research Square. https://doi.org/10.21203/rs.3.rs-7409829/v1

We present the first lightweight Tibetan-English machine translation models optimized for
low-resource settings and edge deployment. Our approach combines (1) a custom tokenizer trained on
Tibetan script, (2) continued pretraining on Tibetan-English corpora, and (3) supervised fine-tuning
on a curated, Buddhist-domain training set, and evaluates the contribution of each component via
ablation.

## Released artifacts

| Artifact | Description | Link |
|---|---|---|
| `mlotsawa-ground-small` | Finetuned T5-small (60M params) | [Hugging Face](https://huggingface.co/billingsmoore/mlotsawa-ground-small) |
| `mlotsawa-ground-base` | Finetuned T5-base (223M params) | [Hugging Face](https://huggingface.co/billingsmoore/mlotsawa-ground-base) |
| `getok-v0` | Custom BPE tokenizer for Tibetan Buddhist texts | [Hugging Face](https://huggingface.co/billingsmoore/getok-v0) |
| `openpecha/cleaned_MT_v1.0.3` | Source Tibetan-English corpus prior to domain curation | [Hugging Face](https://huggingface.co/datasets/openpecha/cleaned_MT_v1.0.3) |

## Repository layout

- `notebooks/` — training and evaluation code for the paper:
  - `Ground/BuddhistOnly/` — the full pipeline for the released models: custom tokenizer training,
    continued pretraining, supervised finetuning (small/base/large), and evaluation (BLEU/chrF/TER,
    BLEURT, COMET, GEMBA, cosine similarity, and qualitative sample translations)
  - `Ablation/` — the ablation study isolating the contribution of the custom tokenizer and continued
    pretraining across dataset sizes (100k/400k/full), plus a domain-curation ablation
    (`FullSizeDataset/UnrestrictedDomain/`) comparing the Buddhist-only training set against an
    unrestricted-domain mix
- `data-curation/` — the domain-tagging pipeline used to curate the Buddhist-only training corpus
  from `openpecha/cleaned_MT_v1.0.3`: unsupervised clustering (via
  [easy-text-clustering](https://pypi.org/project/easy-text-clustering/), itself built on
  [huggingface/text-clustering](https://github.com/huggingface/text-clustering)) to tag each segment
  by domain, and the resulting per-domain index dictionaries (`idx-dicts/`) used to filter the
  corpus. Copied here from the [tibetan-translation-datasets](https://github.com/billingsmoore/tibetan-translation-datasets)
  repo, which holds the fuller history of this dataset's construction.
- `notes.md` — running training notes and observations kept during model development

## Related repositories

- [MLotsawa](https://github.com/billingsmoore/MLotsawa) — the parent Tibetan-English translation
  project this work was developed under
- [tibetan-translation-datasets](https://github.com/billingsmoore/tibetan-translation-datasets) —
  broader dataset creation/curation/formatting work, including the domain-tagging notebooks
  duplicated in `data-curation/` above
- [SimpleTranslationUI](https://github.com/billingsmoore/SimpleTranslationUI) — a Gradio app (also
  deployed as a [Hugging Face Space](https://huggingface.co/spaces/billingsmoore/SimpleTranslationUI))
  that uses `mlotsawa-ground-base` as its free local-CPU translation backend, a real downstream
  application of this work

## Citation

If you use this code, the released models, or the tokenizer, please cite the preprint:

```bibtex
@article{moore2025optimizing,
  title   = {Optimizing T5 for Lightweight Tibetan-English Translation},
  author  = {Moore, Jacob and Lauren, Paula},
  year    = {2025},
  journal = {Research Square},
  doi     = {10.21203/rs.3.rs-7409829/v1},
  url     = {https://doi.org/10.21203/rs.3.rs-7409829/v1},
  note    = {Preprint}
}
```
