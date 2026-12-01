# Cats vs Dogs with Transfer Learning

Image classification with a small training set, comparing a CNN built from scratch against pre-trained VGG-16 (Keras). Data: Dogs vs Cats (Kaggle), not included.

| Model | Validation accuracy |
|---|---|
| Basic CNN | about 73% (overfits) |
| CNN with dropout | about 78% |
| VGG-16 feature extractor + augmentation | about 89.5% |
| VGG-16 fine-tuned (blocks 4 and 5) + augmentation | about 93.9% |

Figures are last-epoch validation scores; there is no separate test set. Based on a taught lab session. Notebook outputs are cleared.
