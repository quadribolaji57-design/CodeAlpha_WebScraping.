# CodeAlpha Task 1: Web Scraping

Internship: CodeAlpha Data Analytics
Author: Odekunle Quadri Bolaji

## Objective
Build a custom dataset by scraping a public website with Python. The dataset is used for the EDA and data visualization tasks in this internship.

## Data Source
[Books to Scrape](https://books.toscrape.com/), a website built for scraping practice.

## Tools
Python, Requests, BeautifulSoup, Pandas, Google Colab

## Method
1. Inspected the page HTML to find where each detail is stored
2. Collected all 50 category links from the homepage
3. Looped through every category and followed the "next" button through all pages
4. Converted star ratings from words ("Three") to numbers (3)
5. Used a clear User-Agent and a 1 second delay between requests
6. Added error handling and removed duplicates by product URL
7. Saved the result to CSV

## Dataset
| Item | Detail |
|---|---|
| Rows | 1,000 books (the full catalog) |
| Categories | 50 |
| Columns | title, category, price, rating, availability, product_url, scraped_at |

## Data Notes
- Prices are stored as text with a £ sign and are cleaned in the EDA task
- The "availability" column is "In stock" for every book, so it carries no information
- Two categories, "Default" (152 books) and "Add a comment" (67 books), are not real genres
- Category sizes vary widely (from 1 to 152 books)

## Files
- `CodeAlpha_WebScraping_v2.ipynb`: scraping code
- `raw_data.csv`: scraped dataset

## How to Run
Open the notebook in Google Colab and run all cells in order.

## Ethics
Scraped for educational purposes only, from a site intended for scraping practice, with delays between requests and no personal data collected.
