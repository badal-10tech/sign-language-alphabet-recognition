# Sign Language Alphabet Recognition

Image classification of hand signs for 24 letters using TensorFlow/Keras. Built for the DataMites project PRAICP-1000-IndiSignLang (Indian Sign Language recognition).

## Results
| Model | Validation accuracy | Test accuracy |
|---|---|---|
| Simple CNN (128x128 input) | 81.8% | 71.2% |
| **MobileNetV2 (224x224, fine-tuned)** | **99.7%** | **98.2%** |

MobileNetV2 made 14 errors on 760 test images.

## Dataset
- 4,972 images, 24 classes (A to Y, without J), 116 to 259 images per class
- 1 exact duplicate removed
- Split: 3,468 train, 743 validation, 760 test (by filename order within each class)

The dataset is not included in this repository.

## Approach
1. Check for broken and duplicate images
2. Resize with padding and apply augmentation (no horizontal flip)
3. Train a simple CNN as a baseline
4. Train MobileNetV2 with ImageNet weights, then fine-tune it
5. Compare models and analyse errors

## How to run
1. Install the libraries (tested with Python 3.11 and TensorFlow 2.20.0):
   ```bash
   pip install tensorflow scikit-learn matplotlib pandas pillow jupyter
   ```
2. Put the dataset in a `data/` folder, one subfolder per letter (`data/A`, `data/B`, ...).
3. Run all cells in `ISL_Recognition_final.ipynb`.

The first run downloads the MobileNetV2 weights. Training saves `isl_model.keras` and `classes.json`.

## Limitations
- The sample images show one hand against a plain background; other people, backgrounds and lighting are untested.
- The test set was used to compare runs, so the test score is likely somewhat optimistic.
- The signs are one-handed, while the Indian Sign Language alphabet mostly uses two hands. The dataset's labelling as ISL still needs to be verified.
- It recognises single still letters, not words or sentences.
