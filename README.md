# Titanic survival prediction

## Files

- Titanic_Machine_Learning.ipynb — Logistic Regression and Random Forest
- Titanic_Deep_Learning.ipynb — two-hidden-layer neural network, using TensorFlow/Keras when available and scikit-learn MLP as a fallback
- Titanic-Dataset.csv — supplied dataset

## Run

Open either notebook in Jupyter and run all cells. Keep the CSV in the same folder. In Colab, upload the notebook and CSV to the same session.

Install dependencies in your notebook environment if needed:

```python
%pip install numpy pandas "scikit-learn>=1.2" matplotlib tensorflow
```

Restart the kernel after installation if prompted. TensorFlow is optional for the fallback.

## Recorded results

All scores use the same stratified split with seed 42. There are 534 training, 178 validation and 179 test rows. Preprocessing is fitted on training data only.

| Model | Test accuracy |
| --- | ---: |
| Logistic Regression | 81.01% |
| Random Forest | 78.77% |
| Neural network (scikit-learn MLP fallback) | 83.24% |

The TensorFlow branch was not run locally because the package download failed. Its accuracy may differ from the fallback, which has no dropout. Run the deep-learning notebook with TensorFlow installed to measure it. These results describe one split of a small dataset.
