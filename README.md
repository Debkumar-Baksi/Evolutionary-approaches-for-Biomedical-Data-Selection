# Evolutionary-approaches-for-Biomedical-Data-Selection

This project implements evolutionary and swarm intelligence approaches (Genetic Algorithm and Particle Swarm Optimization) combined with Support Vector Machines (SVM) for biomedical data selection and classification, specifically focused on heart disease prediction.

## Features

- Dataset loading and preprocessing with standard scaling and train-test splits
- Feature selection using a Genetic Algorithm (GA)
- Feature selection using Particle Swarm Optimization (PSO)
- Combined GA and PSO feature selection using union and intersection methods
- Training and evaluation of an SVM classifier reporting accuracy, confusion matrix, precision, recall, and F1 score
- REST API backend built with Flask
- React frontend for triggering algorithms and making predictions

## How to Install

### Backend

Navigate to the backend directory and install dependencies:

```bash
pip install -r requirements.txt
```

### Frontend

Navigate to the frontend directory (`College_Project/frontend/data_selection`) and install dependencies:

```bash
npm install
```

## How to Run

### Run the Backend

```bash
python app.py
```

### Run the Frontend

```bash
npm run dev
```

## Project Layout

- `College_Project/backend/app.py`: Flask application server and API endpoints
- `College_Project/backend/ga_pso_svm.py`: Core machine learning logic, data loading, GA, PSO, and SVM training functions
- `College_Project/backend/dataset/`: Contains CSV datasets
- `College_Project/frontend/data_selection/`: React application source code and components

For more details, see [docs/GUIDE.md](docs/GUIDE.md).
