<div align="center">

# COVID-19 Country Dashboard

**A Streamlit web app where a logged-in user can search and edit COVID-19 figures and insights for every country.**

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

[Demo Video](https://youtu.be/EKQTuO_rs0Q?is=luFBC0LtWUDopyta)

<img src="docs/screenshot-dashboard.png" alt="Dashboard screenshot" width="800">

</div>

---

## About

This app is for anyone who wants a quick way to compare how COVID-19 affected different countries and continents. It downloads the latest figures for every country (cases, deaths, recovered, tests, active cases and population etc.)

## Features

- **Secure login** – registration and sign-in with bcrypt-hashed passwords
- **SQLite database** – full CRUD using parameterised queries
- **Data page** – search any column and sort the table
- **Dashboard page** – filters, metrics and charts grouped by continent or country
- **Manage page** – add, edit and delete rows

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| Web app | Streamlit |
| Database | SQLite |
| Security | bcrypt |
| Data | pandas, requests |
| Testing | pytest |

## Getting Started

**Prerequisites:** Python 3.11+ and Git.

```bash
git clone https://github.com/H4naf/CST1510_CW2.git
cd CST1510_CW2
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python fetch_data.py               # download the data
python load_data.py                # load it into the database
streamlit run main.py
```

### Configuration

API keys are stored in `.streamlit/secrets.toml`. **Never commit this file.**

## Usage

1. **Register** a new account and **log in**.
2. Open the **Data** page to search and sort the data.
3. Open the **Dashboard** page, choose a column to group by and a column to measure, and use the sidebar filters.
4. Open the **Manage** page to add, edit or delete a row.

## Project Structure

```text
CST1510_CW2/
├── main.py              # Streamlit entry point (login / register / home)
├── pages/
│   ├── 1_Data.py        # Search and sort the data
│   ├── 2_Dashboard.py   # Metrics and charts
│   └── 3_Manage.py      # Add, edit and delete rows
├── app_model/
│   ├── __init__.py      # Makes the folder a package
│   ├── db.py            # Database connection
│   ├── schema.py        # Table definitions
│   ├── session.py       # Login state
│   ├── users.py         # User registration and login
│   └── records.py       # CRUD functions for records
├── DATA/                # raw.csv and the SQLite file
├── walkthroughs/        # Weekly lab notebooks
├── report/              report
├── fetch_data.py        # Downloads data from the API
├── load_data.py         # Loads the data into SQLite
├── requirements.txt
├── .gitignore
└── README.md
```

## Security

- Passwords are hashed and salted with **bcrypt**; plain-text passwords are never stored.
- All SQL values use **parameterised queries** to prevent SQL injection.
- Protected pages check `st.session_state` and stop for logged-out users.
- The database, `users.txt` and `.streamlit/secrets.toml` are listed in `.gitignore`.

## Author

**Hana Fathima** · M01093595 · [GitHub](https://github.com/H4naf)
Built for **CST1510**, Middlesex University.

## Acknowledgements

- **Data:** [disease.sh – Open Disease Data API](https://disease.sh/)
- **Libraries:** [requests](https://docs.python-requests.org/en/latest/index.html), [Streamlit](https://docs.streamlit.io/), [bcrypt](https://pypi.org/project/bcrypt/), [pandas](https://pandas.pydata.org/), [pytest](https://docs.pytest.org/)
- **Generative AI:** *Used for code debugging, errors, understanding confusing codes etc.*