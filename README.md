✍️ MNIST Digit Classifier from Scratch

This project is a hands-on implementation of a two-layer neural network built entirely from scratch using only NumPy. The goal is to classify handwritten digits from the famous MNIST dataset without relying on high-level machine learning frameworks like TensorFlow or PyTorch. This project serves as a deep dive into the core mathematical and algorithmic principles of neural networks.

✨ Features

    From Scratch Implementation: All layers, activation functions, and the training algorithm are implemented using fundamental NumPy operations.

    Two-Layer Network: The model consists of an input layer, one hidden layer, and an output layer.

    Key Algorithms: The project includes functional code for:

        Forward Propagation: To calculate the network's output.

        Backpropagation: To compute the gradients for weight and bias updates.

        Gradient Descent: To iteratively train the model and minimize the cost function.

    Hyperparameter Tuning: Includes functions to find the optimal hidden layer size and regularization strength (lambda).

🛠️ Technologies Used

    Python 3.11

    Numpy: For all numerical operations and matrix manipulations.

    Pandas: For loading and handling the training data.

    Matplotlib: For visualizing predictions and a random digit from the dataset.

🚀 How to Run the Code

    Clone the Repository:
    Bash

git clone https://github.com/your-username/your-repo-name.git
cd mnist-from-scratch

Install Dependencies:
Make sure you have numpy, pandas, and matplotlib installed. If not, you can install them via pip:
Bash

    pip install numpy pandas matplotlib

    Get the Data:
    This project uses the train.csv file from the Kaggle Digit Recognizer competition. Download the file and place it in a data folder within the project directory.

    Run the Notebook:
    Open the mnist-from-scratch.ipynb notebook in a Jupyter environment (such as VS Code with the Jupyter extension or a classic Jupyter Notebook) and run all the cells.

📊 Results

After training for 500 iterations, the model achieved a test accuracy of approximately 87.2% on unseen data. The evaluate_model function in the notebook provides a simple way to test the model's performance on the validation and test sets.

🧠 Core Concepts Implemented

The notebook meticulously implements the mathematical formulas that govern the network's behavior:

    Forward Propagation: A = σ(WA + b) where A is the activation from the previous layer, W is the weight matrix, b is the bias vector, and σ is the activation function (ReLU and Softmax).

    Backpropagation: The algorithm for efficiently computing the gradients, including dW = 1/m * dZ . A_T and dZ_1 = W_2T . dZ_2 * ReLU_deriv(Z_1).

    Cost Function: The model implicitly minimizes the cross-entropy loss, a standard cost function for classification tasks, through the backpropagation process.