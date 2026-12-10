# # Bank Marketing Subscription Prediction

An Artificial Neural Network (ANN) project that predicts whether a bank customer will subscribe to a term deposit (`deposit`: yes/no).

## Project overview

The notebook explores the bank marketing dataset, prepares its features, trains a binary classification model, and evaluates its predictions on a test set.

## Workflow

- Explore customer and campaign data
- Separate features (`X`) from the target (`y`)
- Remove the target and selected unnecessary columns
- One-hot encode categorical features
- Convert the target to binary values: `yes = 1`, `no = 0`
- Split data into training and testing sets (80/20), using stratification and `random_state=42`
- Standardize features
- Train and evaluate an ANN

## Model architecture

- Input layer sized to the number of prepared features
- Dense layer: 32 neurons, ReLU activation
- Dense layer: 16 neurons, ReLU activation
- Output layer: 1 neuron, sigmoid activation
- Optimizer: Adam
- Loss: Binary cross-entropy
- Metric: Accuracy
- Training settings: 30 epochs, batch size 32

## Evaluation

The notebook evaluates the model using:

- Test accuracy and loss
- Confusion matrix
- Precision, recall, and F1-score
- Training and validation accuracy plots
- Training and validation loss plots

One run achieved approximately **83% test accuracy**. Results may vary depending on the data and preprocessing.

## Requirements

- Python 3
- pandas
- NumPy
- scikit-learn
- Matplotlib
- TensorFlow

Install the libraries with:

```bash
pip install pandas numpy scikit-learn matplotlib tensorflow
