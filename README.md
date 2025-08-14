
# Press Release Scraper & Analytics Pipeline (Engro + Competitors)

End-to-end portfolio project: **discover → parse (HTML/PDF) → enrich (TF-IDF, sentiment) → visualize**.  
Works with JS-rendered press pages (Playwright) and falls back to sitemaps + WordPress REST API.

> Notebook: **`Press_Release_Scraper_Analytics_Pipeline.ipynb`**

---

## ✨ Features
- **Discovery:** Playwright (scroll/“Load more”), plus **sitemaps** and **WP-API** fallback
- **Parsing:** requests + BeautifulSoup (HTML) and **pdfminer.six** (PDF first page)
- **Enrichment:** TF-IDF keywords, VADER sentiment, simple rule-based categories
- **Visuals:** Monthly trends (zero-filled), weekday heatmap, keyword bars; optional Plotly/Dash dashboard
- **Resilience:** Headers, retries, timeouts; URL canonicalization; basic date repair from URL

---

## 🧱 Tech Stack
Python · Playwright · Requests · BeautifulSoup · lxml · pandas · numpy · pdfminer.six · scikit-learn · VADER · Matplotlib/Plotly/Dash

---

## 🚀 Quickstart

### 1) Create env & install deps
```bash
# (Conda) recommended
conda create -n press python=3.10 -y
conda activate press

# Install Python packages
pip install -r requirements.txt
```

### 2) Install Playwright browser
```bash
# Windows/macOS
python -m playwright install chromium

# Linux (CI/Servers) — include system deps
python -m playwright install --with-deps chromium
```

### 3) Open the notebook
```bash
jupyter notebook Press_Release_Scraper_Analytics_Pipeline.ipynb
```

> If you run in Jupyter/Colab and see “Playwright Sync API inside asyncio loop” errors, use the **async** functions (already included) and ensure `nest_asyncio.apply()` is called once at the top.

---

## 📁 Repository Structure
```
.
├─ Press_Release_Scraper_Analytics_Pipeline.ipynb   # main notebook
├─ requirements.txt
├─ LICENSE
├─ .gitignore
├─ data/                                            # outputs (kept out of git; sample via .gitkeep)
└─ assets/                                          # screenshots for README
```

---

## 🧪 What’s inside the notebook
1. **Setup**: headers, robust session (retries/backoff)
2. **Discovery**: Playwright scrolling + “Load more”; then **sitemap** harvest; optional **WP-API**
3. **Parsing**: HTML (title/date/body) + PDF first-page text; date normalization
4. **NLP**: TF-IDF keywords, VADER sentiment, simple category tagging
5. **Visuals**: time trends (zero-filled), weekday heatmap, word-count & sentiment
6. **(Optional)** Dash mini-dashboard block

---

## 🧹 Keep the repo light
- Clear notebook outputs before commit:
  ```bash
  jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace Press_Release_Scraper_Analytics_Pipeline.ipynb
  ```
- Or use **nbstripout**:
  ```bash
  pip install nbstripout && nbstripout --install
  ```
- Put large CSV/XLSX in `/data` (ignored by git).

---

## 🔐 Notes
- Only scrape public pages; respect **robots.txt** and site **T&Cs**.
- Heavy bot protection or logged-in areas are out of scope (unless agreed).

---

## 🐞 Troubleshooting
- **Playwright timeout** → increase `max_scrolls`, `pause`, and `REQUEST_TIMEOUT`
- **No links found** → try sitemap/WP-API fallbacks, or check new CSS selectors
- **PDF dates missing** → first-page regex may fail; the code repairs dates from URL patterns (YYYY/MM)

---

## 📝 License
MIT — see `LICENSE`.
