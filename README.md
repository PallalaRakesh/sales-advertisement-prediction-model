# 📈 Sales Advertisement Prediction Model

This project showcases how to build a deep learning model to predict sales based on advertising spending across different media channels. The primary goal is to understand the relationship between advertising budgets and sales, enabling more strategic and data-driven marketing decisions.

## ⚙️ Project Setup

To get started with this project, you need to install the following Python libraries. It's recommended to do this in a virtual environment.

```bash
pip install tensorflow scikit-learn pandas numpy matplotlib seaborn
```

## 📋 Dataset

The model is trained using the `advertising.csv` file. This is a classic dataset for regression problems that contains the following key columns:

  * **`TV`**: The budget spent on TV advertisements.
  * **`Radio`**: The budget spent on radio advertisements.
  * **`Newspaper`**: The budget spent on newspaper advertisements.
  * **`Sales`**: The total sales generated.

## 📝 Step-by-Step Explanation

### 1\. Data Preprocessing

Data preprocessing is a critical step to prepare the data for the neural network.

  * **Data Loading**: The `pandas` library is used to load the `advertising.csv` file into a DataFrame for easy manipulation.
  * **Feature and Target Variables**: We define the advertising budgets (`TV`, `Radio`, `Newspaper`) as our **features** (input variables) and `Sales` as our **target variable** (the value we want to predict).
  * **Train-Test Split**: The dataset is divided into training and testing sets. A common split is **60% for training** and **40% for testing**. The training set is used to train the model, while the testing set is reserved to evaluate its performance on unseen data. It is important to perform this split to ensure the model can generalize to new data and is not just memorizing the training data.

### 2\. Model Architecture

This model uses a **sequential neural network** built with Keras, specifically designed for a regression task.

  * **Input Layer**: This first `Dense` layer is implicitly defined. It expects four input features, corresponding to the four advertising channels. It has a number of neurons (e.g., 4) and uses a **ReLU** activation function.
  * **Hidden Layer(s)**: Intermediate `Dense` layers perform the bulk of the computation, learning complex, non-linear patterns between the advertising spend and sales.
  * **Output Layer**: The final `Dense` layer has a single neuron with a **linear activation function**. This is the standard configuration for regression, as it allows the model to predict a continuous numerical value, which in this case is the sales figure.

### 3\. Training and Evaluation

The model is configured and trained to find the optimal set of weights and biases that minimize prediction errors.

  * **Loss Function**: **Mean Squared Error (`mse`)** is used as the loss function. This is ideal for regression problems as it measures the average squared difference between the predicted sales and the actual sales.
  * **Optimizer**: The `adam` optimizer is used to efficiently adjust the model's parameters during training.
  * **Epochs**: The model is trained over a specific number of **epochs** (i.e 100 epochs). An epoch is one full pass through the entire training dataset. The number of epochs is a hyperparameter that can be tuned to find the best balance between training and preventing overfitting.
  * **Evaluation**: The model's performance is evaluated on the test set, providing a final MSE score to measure how well the model predicts sales on new data.

## 🚀 How to Run the Project

1.  Clone this repository to your local machine.
2.  Install the required libraries.
3.  Ensure the `advertising.csv` file is in the project directory.
4.  Run the Jupyter Notebook or Python script to execute the code.

