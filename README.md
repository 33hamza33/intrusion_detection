# Network intrusion detection with a CNN and LSTM autoencoder

A university project that looks for attacks in network traffic. The model learns what normal traffic looks like, then flags sequences it cannot reconstruct well. It uses the public UNSW-NB15 dataset.

## Results

| Step | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| First model, 95th percentile threshold | 47.7% | 91.6% | 25.6% | 40.0% |
| Same model, tuned threshold | 80.5% | 80.5% | 94.2% | 86.8% |
| Improved model | 84.9% | 84.8% | 94.8% | 89.5% |

**Known limit:** the thresholds in the second and third rows were chosen on the test set, so those results are optimistic. A fair test would choose them on a separate validation set.

## What changed between the models

- A deeper CNN and a bidirectional LSTM
- More training epochs
- A threshold chosen for F1 instead of a fixed percentile

## Run it

1. Open `Untitled1.ipynb` in Google Colab. It holds the full run with its outputs.
2. Create a Kaggle API token and upload `kaggle.json` when asked. Never commit that file.
3. Run the cells in order. Training takes about 30 to 40 minutes.

`intrusion-detection.ipynb` holds another copy of the notebook without the saved results.
