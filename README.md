# Student Marks Prediction

This project implements a **Linear Regression** model to predict student marks based on the number of hours they study. It demonstrates data loading, model training, evaluation, and visualization using Python libraries.

## 📂 Project Structure

- **`scilearn_apply.ipynb`**: The main Jupyter Notebook containing the code for data analysis, model training, and evaluation.
- **`base.csv`**: A basic dataset containing `Hours` and `Marks` columns for initial model testing.
- **`sample_data.csv`**: A more comprehensive dataset including student details like `Study_Hours_Per_Week`, `attendance`, and `Final_Score`.

## 🛠️ Technologies Used

- **Python**
- **Pandas**: For data manipulation and analysis.
- **Scikit-learn**: For implementing the Linear Regression model and evaluating performance metrics.
- **Matplotlib**: For visualizing data distributions and regression lines.
- **NumPy**: For numerical operations.

## 🚀 Usage

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    ```
2.  **Install dependencies** (if not already installed):
    ```bash
    pip install pandas scikit-learn matplotlib numpy
    ```
3.  **Run the Jupyter Notebook**:
    ```bash
    jupyter notebook scilearn_apply.ipynb
    ```

## 📊 Model Performance

The model was evaluated using Mean Absolute Error (MAE), Mean Squared Error (MSE), and Root Mean Squared Error (RMSE).

### Basic Dataset (`base.csv`)
- **MAE**: ~49.5
- **MSE**: ~3118.5
- **RMSE**: ~55.8

### Comprehensive Dataset (`sample_data.csv`)
- **MAE**: ~5.35
- **MSE**: ~53.29
- **RMSE**: ~7.30
- **R² Score**: ~0.33

## 📈 Visualization

The project includes visualizations such as:
- **Histograms**: To show the distribution of final exam scores.
- **Scatter Plots**: To compare actual scores vs. predicted scores with a regression line.

## 📝 Author

Prashant Chhetry 
