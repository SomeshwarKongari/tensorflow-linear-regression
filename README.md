TensorFlow Single-Neuron Linear RegressionA beginner-friendly neural network example using TensorFlow and Keras to model a simple linear relationship ($y = X + 10$) with a single Dense(1) layer and Stochastic Gradient Descent (SGD).OverviewThis repository demonstrates how training duration affects model convergence on synthetic 1D linear data:Dataset: 8 synthetic data points following $y = X + 10$.Architecture: tf.keras.Sequential with a single Dense(1) neuron.Optimizer & Loss: Stochastic Gradient Descent (SGD) minimizing Mean Squared Error (MSE).Comparison: Evaluates model predictions and MSE loss curves across 20 epochs vs. 100 epochs.Repository Structure├── linear_regression_tf.ipynb   # Jupyter Notebook with step-by-step code and plots
├── linear_regression_tf.py      # Standalone Python script version
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation
InstallationClone the repository:git clone https://github.com/<your-username>/tensorflow-linear-regression.git
cd tensorflow-linear-regression
Install the required dependencies:pip install -r requirements.txt
UsageRun the standalone Python script:python linear_regression_tf.py
Or open linear_regression_tf.ipynb in Jupyter Notebook, VS Code, or Google Colab to run the cells interactively.
