\# MNIST Digit Classification using TensorFlow



\## 📌 Project Overview

This project implements a \*\*Feedforward Neural Network (FNN)\*\* using \*\*TensorFlow and Keras\*\* to classify handwritten digits from the MNIST dataset.  

The goal is to demonstrate the end-to-end workflow of a supervised machine learning project, including data preprocessing, model design, training, evaluation, and result analysis.



---



\## 📂 Dataset

\- \*\*Name:\*\* MNIST Handwritten Digits

\- \*\*Training samples:\*\* 60,000

\- \*\*Test samples:\*\* 10,000

\- \*\*Image size:\*\* 28 × 28 (grayscale)

\- \*\*Classes:\*\* Digits 0–9



The dataset is loaded directly using:

```python

tf.keras.datasets.mnist.load\_data()



