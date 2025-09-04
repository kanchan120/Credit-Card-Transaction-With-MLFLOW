# Credit-card-transaction
This project showcases the use of MLflow for tracking, managing, and visualizing Machine Learning experiments. MLflow enables seamless logging of parameters, metrics, artifacts, and models, making it easier to reproduce experiments and compare different models efficiently.

# Preview
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/936bcbf7-a99b-4485-8df1-d67f21f7cdab" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/935aa67f-45ee-40f8-a17f-c14d0846d61e" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/259710dc-b74c-48bc-9f30-882c7353b4c4" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bd015fa6-e992-442e-9765-29b82ac2f19f" />

# 🚀 Key Features

📊 Experiment Tracking – Record metrics, parameters, and artifacts.

📂 Model Registry – Store, version, and manage multiple models.

🔄 Reproducibility – Ensure consistent experiment reruns.

📈 Visualization – Compare model performance with an interactive UI.

🔌 Integration – Compatible with scikit-learn, TensorFlow, PyTorch, and custom ML code.

# 🛠️ Tech Stack

Language: Python

ML Libraries: scikit-learn / TensorFlow / PyTorch

Tracking Tool: MLflow

Data Handling: Pandas, NumPy

# 📦 Installation

Clone the repository

git clone https://github.com/yourusername/mlflow-experiments.git cd mlflow-experiments

Install dependencies

pip install -r requirements.txt

# ▶️ Usage

Start the MLflow UI:

mlflow ui

Open your browser at http://127.0.0.1:5000 to explore experiment logs.

📂 Project Structure project/ │── data/ # Dataset │── notebooks/ # Jupyter notebooks │── src/ # Source code for training │── mlruns/ # MLflow experiment logs │── requirements.txt │── README.md

# 📊 Example MLflow Output

After training, MLflow logs include:

Parameters: learning rate, batch size, etc.

Metrics: accuracy, precision, recall, etc.

Artifacts: model files, performance plots, confusion matrices
