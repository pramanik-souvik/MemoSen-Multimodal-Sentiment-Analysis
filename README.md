# MemoSen: Multimodal Sentiment Analysis of Bengali Memes

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Sentiment classification (positive, neutral, negative) of Bengali memes using both the image and its caption. Meme captions here mix Bangla, English and romanized Bangla, and the sentiment often depends on the picture as much as the words, so text-only or image-only models miss a lot. This repository has a custom fusion model (ResNet18 image features plus a frozen transformer text encoder with recurrent layers on top) and baselines built on pretrained vision-language models: CLIP, BLIP, ViLT, and a YOLOv11n + multilingual BERT pipeline.

The work is part of a manuscript currently under review (see [Paper](#paper)).

## Dataset

The MemoSen dataset is read from `Dataset/multi-sent.xlsx` (columns `image_name`, `Captions`, `Label_Sentiment`) with the meme images in `Dataset/Memes/`. The dataset is not included in this repository.

| Category | Count |
|---|---|
| Total memes | 4,369 |
| Positive | 1,348 |
| Neutral | 291 |
| Negative | 2,730 |
| Bengali captions | 2,545 |
| English captions | 467 |
| Code-mixed captions | 1,357 |

<p align="center">
  <img src="figures/dataset-overview.png" width="480" alt="MemoSen dataset overview">
  <img src="figures/sentiment-distribution.png" width="480" alt="Sentiment class distribution">
</p>

Neutral memes make up under 7% of the data, which is the main difficulty for every model below.

## Models

**Proposed fusion model** (`proposed-model.ipynb`). The notebook records the development path, from a small CNN + BiLSTM through GloVe-style embeddings and SE blocks to the final version:

- Image encoder: ImageNet-pretrained ResNet18, with average- and max-pooled features concatenated and projected to 128 dimensions.
- Text encoder: a frozen transformer (`bert-base-uncased` or `csebuetnlp/banglabert`) followed by a BiLSTM and a BiGRU, mean-pooled and projected to 128 dimensions.
- Fusion: concatenation of the two 128-d vectors, then a two-layer classifier with LayerNorm and dropout.
- Training: AdamW, class-weighted focal loss, a class-balanced `WeightedRandomSampler`, image augmentation (flip, rotation, color jitter), step learning-rate schedule.

**Baselines** (one notebook each, 80/20 random split):

| Notebook | Model |
|---|---|
| `clip.ipynb` | `openai/clip-vit-base-patch32` |
| `blip.ipynb` | `Salesforce/blip-itm-base-coco` |
| `vilt.ipynb` | `dandelin/vilt-b32-mlm` |
| `yolov11n+bert.ipynb` | YOLOv11n image features + `bert-base-multilingual-cased` |

## Results

Baselines on the 874-meme held-out split, final epoch, from the saved notebook outputs:

| Model | Accuracy | Macro F1 |
|---|---|---|
| ViLT | 0.65 | 0.43 |
| CLIP | 0.62 | 0.37 |
| BLIP | 0.62 | 0.37 |
| YOLOv11n + mBERT | 0.586 | 0.531 (weighted) |

All four baselines rarely predict the neutral class, which keeps macro F1 low even when accuracy looks reasonable.

The final runs of the proposed model in `proposed-model.ipynb` currently train and evaluate on the full dataset rather than a held-out split, so their saved scores are not comparable to the table above. A clean held-out evaluation of the proposed model is still to be added. The confusion matrix in `figures/output.png` comes from those runs.

## Repository structure

```
.
├── proposed-model.ipynb       # fusion model, all development iterations
├── clip.ipynb                 # CLIP baseline
├── blip.ipynb                 # BLIP baseline
├── vilt.ipynb                 # ViLT baseline
├── yolov11n+bert.ipynb        # YOLOv11n + multilingual BERT baseline
├── viewData.ipynb             # dataset inspection
├── figures/
│   ├── dataset-overview.png
│   ├── sentiment-distribution.png
│   └── output.png             # confusion matrix
├── requirements.txt
└── LICENSE
```

## Getting started

```bash
git clone https://github.com/pramanik-souvik/MemoSen-Multimodal-Sentiment-Analysis.git
cd MemoSen-Multimodal-Sentiment-Analysis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Place the dataset so that `Dataset/multi-sent.xlsx` and `Dataset/Memes/` sit in the repository root, then open the notebooks with `jupyter notebook`. A CUDA GPU is recommended.

## Paper

*Multimodal Sentiment Analysis of Bengali Memes Using Vision-Language Fusion.* Souvik Pramanik, S. M. Riaz Rahman Antu, Atikul Munna, Md. Ibrahim Khalil, Shak Mohammad Abyad. Manuscript under review, 2025. Citation details will be added once it is published.

## Acknowledgements

Thanks to the MemoSen dataset contributors and to the maintainers of PyTorch, torchvision, Hugging Face Transformers and Ultralytics.

## License

Code is released under the [MIT License](LICENSE). The MemoSen dataset is not covered by this license.
