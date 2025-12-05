1.	Scalable Malicious Website Detection
This repository contains the source code for the paper: “A Hybrid Ensemble–Deep Learning Framework with Novel Metaheucristic Optimization for Scalable Malicious Website Detection” by Ting Yang and JiaBao Sun. The code implements various machine learning, deep learning, and hybrid ensemble models for detecting malicious URLs using both application- and network-layer features.
2.	Repository Contents
File / Folder	Description
XGBC.py	Implements the Extreme Gradient Boosting classifier for URL classification.
RFC.py	Implements the Random Forest classifier for URL classification.
LGBC.py	Implements Light Gradient Boosting classifier for URL classification.
PCA.py	Performs Principal Component Analysis for feature dimensionality reduction.
DNN.py	Implements a standalone Deep Neural Network classifier.
DNN_WDOA.py	DNN with hyperparameters optimized using Weevil Damage Optimization Algorithm (WDOA).
DNN_EVO.py	DNN with hyperparameters optimized using Energy Valley Optimizer (EVO).
DNN_COA.py	DNN with hyperparameters optimized using Coati optimizer.
README.md	This file. Explains repository contents, dependencies, and execution instructions.

3.	Dependencies
The following Python packages are required to run the scripts:
•	Python 3.10
•	NumPy
•	Pandas
•	Scikit-learn
•	XGBoost
•	LightGBM
•	TensorFlow
You can install the required packages using pip:
pip install numpy pandas scikit-learn xgboost lightgbm tensorflow
4.	Execution Instructions
4.1.	Prepare the dataset
o	Place your CSV or dataset files in the data/ folder.
o	Update the paths in the scripts if necessary.
4.2.	Run individual models
o	Example: To train and evaluate the Random Forest model:
python RFC.py
•	Similarly, run XGBC.py, LGBC.py, or DNN.py for other models.
4.3.	Run optimized models
o	Example: To run the DNN with WDOA optimization:
python DNN_WDOA.py
•	Similarly, use DNN_EVO.py or DNN_COA.py for other metaheuristic optimizers.
4.4.	Output
o	Each script prints model evaluation metrics including accuracy, precision, recall, F1-score, specificity, and false positive rate.
o	SHAP explanations are also generated for interpretability if implemented in the script.
* Notes
•	The scripts are designed for offline training and evaluation. Real-time deployment would require additional pipeline integration.
•	Ensure the dataset features match the expected schema used in the code (application-layer and network-layer features).
•	For reproducibility, use the same random seed provided in the scripts.
5.	Reference
If you use this code, please cite:
Ting Yang, JiaBao Sun. "A Hybrid Ensemble–Deep Learning Framework with Novel Metaheuristic Optimization for Scalable Malicious Website Detection."
