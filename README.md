# 🛒 Sales Dashboard (Streamlit)

A small sales management app built with **Streamlit**: register sales, browse them in a table and follow the revenue in a dashboard with charts.

**🌐 Live demo:** https://sistema-vendas-cerri.streamlit.app/

> Free Streamlit apps go to sleep after a period of inactivity. If you see a "This app has gone to sleep" page, click **Yes, get this app back up!** and wait a few seconds.

![Sales dashboard](docs/screenshots/app.png)

> The app interface is in Portuguese, the original language of the project.

---

## ✨ Features

- **Register a sale** from the sidebar: date, seller, product, quantity and value.
- **Validation:** quantity and value must be greater than zero.
- **Sales table** with all the registered sales.
- **Dashboard:** total revenue, a stacked bar chart of revenue by seller and product, and a donut chart of revenue share by product.
- **Sample data:** `vendas.csv` comes with 121 simulated sales from June to October 2026.

## 🛠️ Tech stack

Python · [Streamlit](https://streamlit.io/) · [pandas](https://pandas.pydata.org/) · [Plotly](https://plotly.com/python/)

## 🚀 Running it locally

**Requirement:** Python 3.11 or newer.

```bash
git clone https://github.com/kaiquecerri/sistema-vendas
cd sistema-vendas
pip install -r requirements.txt
streamlit run codigo.py
```

Then open http://localhost:8501. New sales are saved to `vendas.csv`. On Streamlit Community Cloud this file may be reset when the app restarts.

## 📁 Structure

```text
├── codigo.py          # the whole app (form, table and dashboard)
├── vendas.csv         # sample sales data
├── requirements.txt   # pinned dependencies
└── docs/screenshots/  # README images
```

## 🎓 About

Built while following the free **Python and Automation mini course by Hashtag Treinamentos** (class 4: a sales management system). This repository hosts only the web app used in that class.

## 👤 Author

**Kaique Cerri**: [GitHub](https://github.com/kaiquecerri) · [Portfolio](https://kaiquecerri.github.io/portfolio/)
