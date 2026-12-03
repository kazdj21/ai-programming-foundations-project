# Wine Quality Data Workflow (AI Programming Foundations Capstone Project)

## Project Description
This project builds a reproducible exploratory data analysis workflow in Python (`data_workflow.ipynb`) as a clean, modular foundation for future machine learning and AI work. It includes documented functions for data ingestion, cleaning, exploratory analysis, and three labeled visualizations built with NumPy, Pandas, Matplotlib, and Seaborn. The analysis uses the **Wine Quality Dataset** (Red and White Portuguese *Vinho Verde* wines) from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality).

## Repository Contents
- `data_workflow.ipynb` — Main Jupyter Notebook containing data loading, cleaning functions, exploratory analysis, visualizations, and summary findings.
- `winequality-red.csv` — Red wine physicochemical and sensory quality dataset.
- `winequality-white.csv` — White wine physicochemical and sensory quality dataset.
- `winequality.names` — Dataset attribute and metadata documentation.
- `requirements.txt` — Pinned project dependencies generated with `pip freeze > requirements.txt`.
- `module_summary.pdf` — Written summary report and interpretation.

## How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/kazdj21/ai-programming-foundations-project.git
cd ai-programming-foundations-project
```

### 2. Set Up a Virtual Environment and Install Dependencies
Create and activate a Python virtual environment, then install the required packages:

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

*(If updating dependencies, regenerate `requirements.txt` with `pip freeze > requirements.txt`.)*

### 3. Open and Run `data_workflow.ipynb`
Ensure `winequality-red.csv` and `winequality-white.csv` remain in the same folder as `data_workflow.ipynb`.

1. Launch Jupyter Notebook (or open the project in PyCharm / VS Code):
   ```bash
   jupyter notebook data_workflow.ipynb
   ```
2. Select the `.venv` Python kernel.
3. Run all cells from top to bottom (**Kernel → Restart & Run All** or **Run All**) to reproduce all cleaning outputs, tables, and figures.
```