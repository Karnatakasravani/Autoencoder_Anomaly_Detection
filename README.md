\# Autoencoder for Anomaly Detection



\## Project Overview

This project implements an \*\*unsupervised anomaly detection system\*\* using an \*\*Autoencoder neural network\*\* built with TensorFlow and Keras.  

The model is trained only on normal data and uses \*\*reconstruction error\*\* to identify anomalies.



This project was completed as part of a \*\*mandatory Data Science / Machine Learning task\*\*.



---



\## Objective

\- Build an autoencoder model for anomaly detection  

\- Learn encoder–decoder architecture  

\- Use reconstruction error as anomaly score  

\- Apply threshold-based classification  

\- Evaluate using Precision, Recall, and F1-score  



---



\## Tools \& Technologies Used

\- Python  

\- TensorFlow / Keras  

\- NumPy  

\- Pandas  

\- Scikit-learn  

\- Matplotlib  

\- Seaborn  

\- Jupyter Notebook  



---



\## Project Structure


autoencoder-anomaly-detection/

│

├── Autoencoder\_Anomaly\_Detection.ipynb

├── README.md

├── requirements.txt

└── data/

└── creditcard.csv



---



\## How to Run the Project



1\. Clone the repository:

```bash

git clone <your-github-repo-link>

cd autoencoder-anomaly-detection



2\. Install Dependencies:
pip install -r requirements.txt



3\. Run the notebook:

jupyter notebook



4\. Open and run:

Autoencoder\_Anomaly\_Detection.ipynb



* Run all cells from top to bottom.



---

\## Methodology



* Data preprocessing using MinMaxScaler
* Training autoencoder only on normal samples
* Validation set used to compute reconstruction error
* Threshold selected using 95th percentile
* Evaluation performed on test data
* Visualizations:

&nbsp;	- Reconstruction error distribution

&nbsp;	- Latent space using PCA

---

\## Results



After training the model, the following metrics were achieved:

Precision: 0.02706270627062706

Recall: 0.8367346938775511

F1-score: 0.052429667519181586



---

\## Key Learnings

* Understanding autoencoder architecture
* Importance of reconstruction error
* Threshold tuning for anomaly detection
* Trade-off between precision and recall
* Visualization of latent representations

---





Author



Venkata Naga Sravani Karnataka



























