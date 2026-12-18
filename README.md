# Healthcare Analytics Project

## Overview
Healthcare analytics project for a medical center. It collects, cleans, and analyzes data about patients, doctors, appointments, revenues, and expenses. The results are presented in an interactive Power BI dashboard, with supporting analysis in Python and SQL.

## Project Structure
```text
Healthcare-Analytics/
├── data_raw/                # Raw Excel and CSV files
├── data_processed/          # Processed datasets
├── sql_scripts/             # SQL scripts
├── python_scripts/          # Python analysis scripts
├── powerbi_dashboard/       # Power BI dashboard files
└── README.md
```

## Main Analysis
The main analysis notebook is:
- `python_scripts/Healthcare_Data_Analysis.ipynb`

## Requirements
- Python 3.8+
- pandas, numpy, matplotlib, scikit-learn
- Power BI Desktop
- Git

## Run the Analysis
```bash
git clone https://github.com/mhmd-ebrahim-1/Healthcare-Analytics.git
cd Healthcare-Analytics
pip install pandas numpy matplotlib scikit-learn
jupyter notebook python_scripts/Healthcare_Data_Analysis.ipynb
```

## Project Flow
1. Load raw Excel/CSV data
2. Clean and process the data with Python
3. Perform exploratory analysis and visualization
4. Export processed data for reporting
5. Build the interactive Power BI dashboard
6. Use SQL for database-oriented analysis

## Analysis Areas
- Patient, doctor, and appointment volumes over time
- Attendance and no-show patterns by specialty and period
- Revenue and expense tracking with category breakdowns
- Operational KPIs for medical-center management

## Repository Guide
| Folder | Contents |
| --- | --- |
| `data_raw/` | Source Excel/CSV extracts |
| `data_processed/` | Cleaned datasets ready for reporting |
| `python_scripts/` | Python EDA and preparation notebooks/scripts |
| `sql_scripts/` | SQL analysis queries |
| `powerbi_dashboard/` | Power BI report files |

## Dashboard Coverage
The Power BI dashboard includes:
- Total patients, doctors, and appointments
- Attendance and no-show rates
- Revenue and expense tracking
- Time-based analysis
- Medical specialty analysis
- Expense breakdown by category

## License
MIT — see [LICENSE](LICENSE).
