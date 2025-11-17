# Zameen.com Property Listings Analysis

Files:
- `zameen_analysis_notebook.ipynb` — runnable Jupyter/Colab notebook (in this package).
- `executive_report.pdf` — concise executive summary and recommendations.
- `outputs/` — when you run the notebook, cleaned CSVs and figures will be saved here.

How to run:
1. Open `zameen_analysis_notebook.ipynb` in Google Colab.
2. Run *all* cells. The notebook will fetch the Google Sheet using the sheet ID present in the notebook.
3. Inspect `outputs/` after completion.

Dataset source:
https://docs.google.com/spreadsheets/d/12JWizEwTPYgXOmh_762iy-Q5694zxhlO/edit?gid=2004884327

Notes:
- The notebook includes a `parse_price` function that converts common price labels (Crore, Lakh) to PKR numeric values.
- Column names may differ; adjust the column detection code if your sheet has different headers.
