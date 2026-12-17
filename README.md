# Web Scraping with Python and BeautifulSoup: Amazon iPad titles, prices and ratings to CSV

**A beginner-friendly Python web scraping project: search Amazon.in for "ipad", follow each product link, pull the title, price and rating with BeautifulSoup, clean it with pandas and save a CSV.** One Jupyter notebook.

![Final DataFrame](Snippets/Final_amazon_IPAD_datarame.png)

---

## What this project does

1. Requests the Amazon.in search page `https://www.amazon.in/s?k=ipad` with browser-like headers (User-Agent, Accept-Language, Referer).
2. Collects the product links from the results.
3. Opens each product page and extracts the **title**, **price** and **rating** with small helper functions (`get_title`, `get_price`, `get_rating`) that return an empty string when a field is missing.
4. Builds a pandas DataFrame, turns blank titles into NaN, drops them, and writes the result to CSV.

## Architecture

```mermaid
flowchart TB
    S["Amazon.in search<br/>?k=ipad"] -->|requests + headers| P1["BeautifulSoup<br/>collect product links"]
    P1 --> LOOP["For each link:<br/>requests product page"]
    LOOP --> P2["BeautifulSoup<br/>get_title · get_price · get_rating"]
    P2 --> DF["pandas DataFrame<br/>clean blanks"]
    DF --> CSV["CSV file"]
```

## Prerequisites

- Python 3.9+ and Jupyter (Notebook, Lab or VS Code)
- Packages: `requests`, `beautifulsoup4`, `pandas`, `numpy`

## Setup and run

```bash
git clone https://github.com/deept-agl/Web_scraping_Amazon_data_using_BeautifulSoup_Python.git
cd Web_scraping_Amazon_data_using_BeautifulSoup_Python
pip install requests beautifulsoup4 pandas numpy jupyter
jupyter notebook Amazon_web_scraping_ipad_data.ipynb
```

Run the cells from top to bottom. To scrape something else, change `URL` in the main cell (for example `https://www.amazon.in/s?k=kindle`). Put your own browser's User-Agent string in `HEADERS` if requests get blocked.

## Expected output

A DataFrame and a CSV with one row per iPad listing: full title (model, generation, storage, colour), price in ₹, and the star rating text (for example "4.5 out of 5 stars"), like the screenshot above.

## Troubleshooting

| Problem | Fix |
|---|---|
| Empty DataFrame | Amazon served a captcha or a different layout. Use a real User-Agent, slow down (add `time.sleep`), or try later. |
| Titles found but prices empty | Amazon changes its HTML class names. Inspect the page and update the selectors in `get_price`. |
| `ModuleNotFoundError: bs4` | `pip install beautifulsoup4` |

## Please scrape responsibly

This is for learning. Check the site's terms of service and robots.txt, keep the number of requests small, and don't use scraped data commercially. For real projects, use an official API where there is one.

## What you'll learn

- HTTP requests with headers in Python
- Parsing HTML with BeautifulSoup: `find`, `find_all`, attributes and text
- Defensive extraction when fields are missing
- Turning scraped data into a clean pandas DataFrame and CSV
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
