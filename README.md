# GSK Pending Order Report — v2

Daily report generator for GSK/Haleon marketplace orders (Shopee, TikTok, Lazada).

## What's new in v2

**MP SLA calculation updated** — all three marketplaces now use a time-based rule:

| Marketplace | Before 2:00 PM | At/after 2:00 PM |
|---|---|---|
| Shopee | SLA = same day | SLA = next day |
| TikTok | SLA = same day | SLA = next day |
| Lazada | SLA = same day | SLA = next day |

v1 used ordered date + 1 day for all marketplaces regardless of time.

## Deploy on Streamlit Community Cloud

1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io) → New app
3. Select repo, branch `main`, main file `app.py`
4. Deploy

## Local setup

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Files

| File | Purpose |
|---|---|
| `app.py` | Full Streamlit app — report generation + inline order updates |
| `requirements.txt` | Python dependencies |
| `README.md` | This file |
