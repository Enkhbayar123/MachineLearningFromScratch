Machine Learning From Scratch

This repository contains Python implementations of fundamental Machine Learning algorithms, built from scratch using numpy and other core libraries. The primary goal of this project is to provide a deep understanding of the mathematics and mechanics behind these algorithms by implementing them without relying on high-level machine learning libraries like Scikit-Learn (except for comparison benchmarks).

📂 Project Structure

The repository is organized into Jupyter Notebooks, each focusing on specific algorithms or concepts.

1. Supervised Learning

Multi-Layer Perceptron (MLP) (MLP.ipynb)

Implementation of a feedforward neural network.

Includes manual backpropagation and gradient descent.

Applied to the MNIST dataset for digit classification.

Radial Basis Function Network (RBFN) (RBFN.ipynb)

Implementation of RBF Networks.

Tasks: Function approximation and "Circle in the Square" classification.

Explores the effect of different bandwidths ($\sigma$) and number of centers ($k$).

k-Nearest Neighbors (kNN) (kNN_and_Random_Forest.ipynb)

Implementation of the kNN classification algorithm.

Applied to raw MNIST images and PCA-reduced features.

Random Forest: Includes a comparison using sklearn's Random Forest implementation.

2. Unsupervised Learning & Clustering

k-Means Clustering (kMeans.ipynb)

Implementation of the k-Means algorithm.

Applied to a subset of the MNIST dataset (digits '3' and '9').

Includes experiments on raw data and reduced dimensional spaces.

Density Estimation (density_estimation.ipynb)

Implementation of Histogram-based estimation, Kernel Density Estimation (KDE), and Gaussian Distribution with Maximum Likelihood Estimation (MLE).

Analyzes height and weight datasets.

3. Dimensionality Reduction & Visualization

PCA and LDA (PCA_and_LDA.ipynb)

Principal Component Analysis (PCA): Unsupervised dimensionality reduction.

Linear Discriminant Analysis (LDA): Supervised dimensionality reduction.

Visualizes MNIST digits in 2D latent spaces.

t-SNE (tSNE.ipynb)

Application of t-Distributed Stochastic Neighbor Embedding for high-dimensional data visualization using the MNIST dataset.

🛠️ Technologies & Libraries

Python 3.x

NumPy: For all matrix operations and linear algebra.

Matplotlib: For data visualization and plotting results.

Pandas: For data handling.

Scikit-Learn: Used primarily for loading datasets, comparing implementations (e.g., Random Forest), or preprocessing.

🚀 Getting Started

Clone the repository:

git clone [https://github.com/yourusername/MachineLearningFromScratch.git](https://github.com/yourusername/MachineLearningFromScratch.git)
cd MachineLearningFromScratch


Install dependencies:
Ensure you have Python installed, then install the required packages:

pip install numpy matplotlib pandas scikit-learn jupyter


Run the notebooks:
Start Jupyter Lab or Notebook to explore the files:

jupyter notebook


📊 Datasets

MNIST: The primary dataset used for classification and clustering tasks (handwritten digits).

Circle in the Square: A synthetic dataset used for testing non-linear classification capabilities (RBFN).

Weight-Height: Used for density estimation examples.

🤝 Related Implementations

For Deep Learning implementations (CNNs, etc.) built from scratch, check out the related directory Deep-Learning-From-Scratch (if available in your file structure), which includes:

NeuralNetworkFromScratch.ipynb

ConvolutionalNeuralNetworkFromScratch.ipynb
