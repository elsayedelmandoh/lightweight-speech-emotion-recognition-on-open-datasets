# Lightweight Speech Emotion Recognition on Open Datasets

<figure align="center">
  <img src="docs/02-results/figures/fig05-cnn1d_training_curves.png" alt="CNN training curves" width="80%">
  <figcaption>CNN training/validation accuracy and loss over 80 epochs. Early stopping triggered at epoch 67</figcaption>
</figure>

## Table of Contents

- [Overview](#overview)
- [Key features](#key-features)
- [Project structure](#project-structure)
- [Setup](#setup)
- [Usage](#usage)
- [Testing](#testing)
- [Methodology](#methodology)
- [Team](#team)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)


## Overview

CISC-867 deep learning course project. Speech emotion recognition (SER) on RAVDESS using a lightweight 1D CNN on log-mel-spectrograms, compared against a classical MFCC + SVM baseline. Optimized for CPU inference and cross-speaker generalization.

- **Problem**: classify 6 shared acted emotions (neutral, calm, happy, sad, angry, fearful) from short (~4s) speech clips with a model small enough to run on a CPU laptop.
- **Dataset**: RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song). 24 actors, 6 shared emotions (speech + song channels), 1628 train / 264 val / 176 test (speaker-disjoint: actors 1-19 / 20-22 / 23-24). 384 speech files for disgust/surprised dropped for 6-class compatibility.
- **Main model**: 1D CNN on 128-band log-mel-spectrograms, ~150k parameters, < 1 ms/sample CPU latency.
- **Baseline**: MFCC (240-dim: mean/std of MFCC + delta + delta-delta) + grid-searched SVM.
- **Comparison axes**: test accuracy, model size, CPU inference latency.


## Key features

- **Lightweight CNN**: 3 Conv1D blocks + adaptive avg pool, ~150k params, fits in <600 KB on disk.
- **CPU-optimized**: per-sample inference < 1 ms on a modern laptop CPU.
- **Speaker-disjoint split**: actors 1-19 train, 20-22 val, 23-24 test, ensures cross-speaker generalization is measured.
- **Two pipelines in one repo**: classical MFCC + SVM baseline and 1D CNN on mel, side-by-side in 08.
- **Reproducible**: fixed splits, seed=42 (via `src/config/config.py` SEED), all hyperparameters in `src/config/config.py`.
- **Augmentation**: optional SpecAugment (time and frequency masking) for CNN training.


## Project structure

```
lightweight speech emotion recognition on open datasets/
|
├── data/
│   ├── raw/                        # original ravdess audio
│   ├── processed/                  # X_{train,val,test}_{mel,mfcc}.npy, y_*.npy
│   ├── models/                     # svm_best.pkl, cnn1d_best.pth, cnn1d_meta.json
│   ├── predictions/                # comparison_results.json
│   └── samples/                    # small test samples
|
├── docs/
│   ├── 01-project-definition/      # problem, scope, deliverables
│   ├── 02-results/
│   └── 03-deliverables/            # midterm/final report, presentation
|   
├── notebooks/                      # sequential, run in order
│   ├── 00-preliminary-experiments/00-quickstart.ipynb
│   │   ├── artifacts/
│   │   ├── 00-quickstart.ipynb
│   │   ├── 01-data-acquisition.ipynb
│   │   ├── 02-eda.ipynb
│   │   ├── 03-data-preprocessing.ipynb
│   │   ├── 04-feature-engineering.ipynb
│   │   ├── 05-model-training.ipynb
│   │   ├── 06-model-evaluation.ipynb
│   │   └── 07-model-testing.ipynb
|   |
│   ├── 01-data-acquisition/
│   │   ├── 00-quickstart.ipynb
│   │   └──01-data-acquisition.ipynb
|   |
│   ├── 02-eda/
│   │   ├── 00-quickstart.ipynb
│   │   └──02-eda.ipynb
|   |
│   ├── 03-data-preprocessing/
│   │   ├── 00-quickstart.ipynb
│   │   └──03-data-preprocessing.ipynb
|   |
│   ├── 04-feature-engineering/
│   │   ├── 00-quickstart.ipynb
│   │   └──04-feature-engineering.ipynb
|   |
│   ├── 05-model-training/
│   │   ├── 00-quickstart.ipynb
│   │   ├── 05.1-svm-baseline.ipynb
│   │   └── 05.2-cnn-1d.ipynb
|   |
│   ├── 06-model-evaluation/
│   │   ├── 00-quickstart.ipynb
│   │   ├── 06.1-svm-baseline.ipynb
│   │   └── 06.2-cnn-1d.ipynb
|   |
│   ├── 07-model-testing/
│   │   ├── 00-quickstart.ipynb
│   │   ├── 07.1-svm-baseline.ipynb
│   │   └── 07.2-cnn-1d.ipynb
|   |
│   ├── 08-comparision/
│   │   ├── 00-quickstart.ipynb
│   │   └── 08-svm-vs-cnn.ipynb
|   |
│   └── 09-additional-results/
│       ├── 00-quickstart.ipynb
│       ├── Wav2Vec2-panns-cnn-2d.ipynb
│       └── README.md
|   
├── src/
│   ├── config/               
│   │   └── config.py               # typed settings (hyperparameters, paths)
|   |
│   ├── utils/
│   │   ├── data_acquisition.py     
│   │   ├── data_preprocessing.py    
│   │   ├── eda.py                  
│   │   └── feature_engineering.py  # extract_mel, extract_mfcc, augmentation
|   |
│   ├── models/
│   │   ├── cnn1d_model.py          # LightweightCNN1D, train_cnn, predict_cnn, load_cnn
│   │   └── svm_model.py            # train_svm, predict_svm, load_svm
|   |
│   └── setup.py                    # ensure_directories()
|   
├── tests/                          # pytest
|       └── test_smoke.py    
|
├── app.py                          # entrypoint (stub)
├── pyproject.toml                  # python 3.12, pytest config
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
└── .env.example       
```


## Setup

Prerequisites:

- [Git](https://git-scm.com/)
- [Anaconda](https://www.anaconda.com/) or Miniconda
- Python 3.12

```bash
# create and activate environment
conda create -n envname python=3.12 -y
conda activate envname

# install dependencies
conda install pip -y
pip install -r requirements.txt

# environment variables
cp .env.example .env   
```


## Usage

Run notebooks in numerical order (00 -> 08):

```bash
jupyter notebook
```

or run individual stages:

```bash
# 1. acquire and preprocess ravdess (notebooks 01-03)
# 2. extract features (notebook 04): mel (128x251) and mfcc (240)
# 3. train models (notebooks 05.1, 05.2): svm and 1d cnn
# 4. evaluate on val set (notebooks 06.1, 06.2)
# 5. test on held-out actors 23-24 (notebooks 07.1, 07.2)
# 6. compare models (notebook 08)
```

Expected outputs after a full run:

- `data/processed/X_{train,val,test}_mel.npy`   (n, 128, 251)  float32
- `data/processed/X_{train,val,test}_mfcc.npy`  (n, 240)        float32
- `data/models/svm_best.pkl`        SVM with probability=True
- `data/models/mfcc_scaler.pkl`     standard scaler for MFCC features
- `data/models/cnn1d_best.pth`      1D CNN state dict
- `data/models/cnn1d_meta.json`     train history, val acc, latency stats
- `data/predictions/comparison_results.json`  side-by-side metrics


## Testing

```bash
pytest
```

Configured via `pyproject.toml` (testpaths: `tests/`, pythonpath includes `.`).


## Methodology

**Preprocessing**: 16 kHz mono audio, 4s clips, log-mel-spectrogram with 128 mel bands and 251 time frames, per-sample zero-mean unit-std normalization for CNN. MFCC with 40 coefficients, plus delta and delta-delta, mean and std pooled (240-dim vector) for SVM.

**Speaker-disjoint split**: actors 1-19 (1628 samples) for training, 20-22 (264) for validation, 23-24 (176) for test. No speaker overlap between splits.

**1D CNN architecture** (lightweight, CPU-friendly):

```
input (128, 251) log-mel
  -> conv1d(128->64, k=5) + batchnorm + relu + maxpool(2)
  -> conv1d(64->128, k=5) + batchnorm + relu + maxpool(2)
  -> conv1d(128->128, k=3) + batchnorm + relu + adaptiveavgpool(1)
  -> dropout(0.3)
  -> linear(128, 6)
```

~150k parameters, <600 KB on disk.

**Training**: AdamW (lr=1e-3, weight_decay=1e-4), OneCycleLR (max_lr=3e-3), label smoothing 0.1, SpecAugment (time mask=30, freq mask=12, n=2), early stopping on val acc with patience 20.

**SVM baseline**: standard scaler on 240-dim MFCC, grid-searched RBF (C in {0.1, 1}), linear (C in {0.1, 1, 10}), and polynomial (degree 2, C in {1, 10}) kernels, `probability=true`.


## Team

### Members
- **Elsayed Elmandoh**
- **Khaled Ashoush**
- **Salma Essam**

### Code responsibilities (notebooks)

| Notebook | Elsayed | Khaled | Salma |
|----------|---------|--------|-------|
| 00-preliminary-experiments | Primary | Primary | Primary |
| 01 Data acquisition | -- | Primary | -- |
| 02 EDA | -- | Primary | Primary |
| 03 Preprocessing | -- | Primary | Primary |
| 04 Feature engineering | -- | Primary | Primary |
| 05.1 SVM baseline | Primary | -- | Primary |
| 05.2 CNN 1D | Primary | -- | -- |
| 06.1 SVM evaluation | Primary | Primary | -- |
| 06.2 CNN evaluation | Primary | -- | Primary |
| 07.1 SVM testing | Primary | Primary | -- |
| 07.2 CNN testing | Primary | -- | Primary |
| 08 Comparison | Primary | Primary | Primary |

### Report & presentation

| Deliverable | Contributors |
|-------------|--------------|
| Midterm report | Elsayed, Salma, Khaled |
| Final report | Elsayed, Salma, Khaled |
| Presentation script | Elsayed, Salma, Khaled |
| Presentation slides | Salma |

### Workflow

- All three members contribute to the full pipeline, code reviews, pull requests, and discussion are shared
- Reports are joint efforts: all team members contribute to the draft, then we all review and edit
- Presentation script is written collaboratively, Salma builds the slides from the agreed script

# Future Work
**[https://github.com/elsayedelmandoh/lightweight-speech-emotion-recognition-on-open-datasets/tree/main/notebooks/09-additional-results](https://github.com/elsayedelmandoh/lightweight-speech-emotion-recognition-on-open-datasets/tree/main/notebooks/09-additional-results)**
## Model Categories

### 1. Classical Machine Learning
| Model | Description |
|-------|-------------|
| **Support Vector Machine (SVM)** | Traditional ML baseline using MFCC features with RBF kernel and GridSearchCV optimization |

### 2. Deep Learning (1D)
| Model | Description |
|-------|-------------|
| **CNN1D + Attention + BiLSTM** | One-dimensional convolutional neural network with attention mechanism and bidirectional LSTM for temporal feature extraction |

### 3. Deep Learning (2D)
| Model | Description |
|-------|-------------|
| **CNN2D + Attention + BiLSTM** | Two-dimensional convolutional neural network with attention mechanism and bidirectional LSTM for spectrogram-based feature learning |

### 4. Transfer Learning
| Model | Description |
|-------|-------------|
| **PANNs CNN14** | Pretrained audio neural network from the PANNs (Pretrained Audio Neural Networks) family, fine-tuned for emotion recognition |

### 5. Self-Supervised Learning
| Model | Description |
|-------|-------------|
| **Wav2Vec2 Base** | Facebook's wav2vec2.0 model leveraging self-supervised pretraining on large speech corpora, adapted for emotion classification |

## Contributing

Contributions are welcome. To propose a change:

- Fork the repository.
- Create a branch for your change.
- Make changes, commit with clear messages.
- Push to your fork and open a pull request.


## License

Course project. RAVDESS is licensed CC BY 4.0.

### Citing RAVDESS

The RAVDESS dataset is released under a Creative Commons Attribution license. Please cite the RAVDESS if it is used in your work in any form. Published academic papers should use the academic paper citation. Personal works, such as machine learning projects or blog posts, should provide a URL to the Zenodo page, though a reference to the PLOS ONE paper would also be appreciated.

**Academic paper citation**

Livingstone SR, Russo FA (2018) The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS): A dynamic, multimodal set of facial and vocal expressions in North American English. PLOS ONE 13(5): e0196391. https://doi.org/10.1371/journal.pone.0196391

**Personal use citation**

Include a link to the Zenodo page: https://zenodo.org/record/1188976

## Author

Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
