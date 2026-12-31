# Guide

## How the Code Works

The application loads a biomedical CSV dataset containing heart disease records and a target column. The features are scaled using `StandardScaler` and split into training and testing sets. Optimization algorithms (Genetic Algorithm and Particle Swarm Optimization) evaluate subsets of features by training and scoring an SVM model. The best feature subsets are used to train a final SVM model, which is serialized along with the feature mask and scaler for inference.

## Main Modules and Functions

### `ga_pso_svm.py`

- `load_dataset(folder)`: Loads the latest CSV dataset found in the given folder and separates features (`X`) from the target (`y`).
- `preprocess(X, scaler_path)`: Scales input features using `StandardScaler`.
- `split_data(X, y, test_size)`: Splits data into stratified train and test sets.
- `evaluate_mask(mask, X_train, X_test, y_train, y_test)`: Evaluates a boolean or binary feature mask using an SVM classifier and returns accuracy, confusion matrix, precision, recall, and F1 score.
- `run_ga(...)`: Executes a Genetic Algorithm using DEAP for feature selection and saves an evolution plot (`ga_evolution.png`).
- `run_pso(...)`: Executes Binary Particle Swarm Optimization using PySwarms for feature selection and saves an evolution plot (`pso_evolution.png`).
- `combine_masks(mask1, mask2, method)`: Combines two feature masks using either union or intersection methods.
- `train_final_svm(...)`: Trains and serializes the final SVM model (`svm_model.pkl`) and saves the feature mask (`feature_mask.npy`).

### `app.py`

Exposes HTTP endpoints via Flask:

- `POST /predict`: Accepts raw feature values, scales them, applies the saved feature mask, and returns the SVM prediction.
- `GET /run_ga`: Runs the Genetic Algorithm, trains the SVM on the resulting features, and returns evaluation metrics.
- `GET /run_pso`: Runs Particle Swarm Optimization, trains the SVM, and returns evaluation metrics.
- `GET /run_combined`: Runs both GA and PSO, combines their masks via union and intersection, trains SVMs on both, and returns comparative metrics.

## Configuration

- Random seed and test split proportions are fixed in helper calls (e.g., `random_state=42`, `test_size=0.3`).
- GA parameters include number of generations (`NGEN=25`), population size (`POP=40`), crossover probability (`CX_PB=0.5`), and mutation probability (`MUT_PB=0.2`).
- PSO parameters include cognitive parameter (`c1=0.5`), social parameter (`c2=0.3`), inertia weight (`w=0.9`), and neighborhood size (`k=3`).

## Inputs and Outputs

- **Inputs**: CSV files containing numerical biomedical features and a `target` column. Prediction requests accept JSON payloads with a list of numerical features.
- **Outputs**: Trained model files (`svm_model.pkl`), feature masks (`feature_mask.npy`), data scalers (`scaler.pkl`), generation plot images (`ga_evolution.png`, `pso_evolution.png`), and JSON responses containing predictions, accuracy, precision, recall, F1 scores, and confusion matrices.
