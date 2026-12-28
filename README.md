# Ammonia in an Industrial Discharge: Before and After a Stricter Limit

## Project description

This project is a statistical analysis in a Jupyter Notebook. It uses monthly discharge monitoring data from one industrial plant in Joslin, Illinois, and asks whether the monthly maximum ammonia concentration changed after much stricter limits appeared in January 2013. It includes descriptive statistics, three figures, a Mann-Whitney U test and checks of the result.

## Dataset

Discharge monitoring data for permit IL0003913 (Tyson Fresh Meats, Joslin), January 2007 to December 2026, downloaded on December 28, 2026 from the [EPA NPDES Monitoring Data Download](https://echo.epa.gov/help/loading-tool/monitoring-data-download-help). The original file is included as `tyson_joslin_discharge.csv`.

## Files

| File | Content |
|---|---|
| `analysis.ipynb` | The complete analysis |
| `module_summary.pdf` | Written report with citations |
| `tyson_joslin_discharge.csv` | The original dataset |
| `requirements.txt` | Package versions |

## How to run the project

You need Git and Python 3.12 or higher.

1. Clone the repository:

   ```bash
   git clone https://github.com/zanardiluca1994-jpg/data-statistical-reasoning-project.git
   cd data-statistical-reasoning-project
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate         # Windows
   source .venv/bin/activate      # macOS or Linux
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook analysis.ipynb
   ```

5. Choose **Run > Run All Cells**. All cells should run without errors.

`requirements.txt` was created with `pip freeze > requirements.txt`.