#  IMDb Top 250 Movies Scraper  
**CodeAlpha Internship – Web Scraping Task**

This project demonstrates web scraping using Python to collect data from IMDb’s Top 250 Movies list. The objective is to extract key movie information and organize it into a structured dataset suitable for analysis, visualization, or integration into other applications like recommendation systems.

---

##  Project Overview

The notebook performs the following tasks:

- Accesses IMDb's Top 250 Movies page
- Extracts the following attributes:
  - 🎖️ Rank
  - 🎬 Title
  - 📅 Release Year
  - ⭐ IMDb Rating
  - 🔗 Movie URL
- Stores the results in a **Pandas DataFrame**
- Exports the dataset to a **CSV file**

---

##  File Structure

| File Name                  | Description                                                   |
|----------------------------|---------------------------------------------------------------|
| `IMDb_Top_250_movies.ipynb` | Jupyter Notebook containing web scraping code and CSV export |

---

##  Tools & Libraries

- **Python 3**
- `requests` – Fetches IMDb web page content  
- `BeautifulSoup (bs4)` – Parses HTML structure  
- `pandas` – Structures data and exports to CSV  
- `numpy` – Minor array operations  

---

##  Sample Output

Here’s a preview of the dataset created:

| Rank | Title                     | Year | Rating | URL                                   |
|------|---------------------------|------|--------|----------------------------------------|
| 1    | The Shawshank Redemption  | 1994 | 9.2    | https://www.imdb.com/title/tt0111161/ |
| 2    | The Godfather             | 1972 | 9.1    | https://www.imdb.com/title/tt0068646/ |
| ...  | ...                       | ...  | ...    | ...                                    |

---

##  Source

- [IMDb Top 250 Movies](https://www.imdb.com/chart/top/)

---

##  Future Enhancements

- Include genres, directors, or runtime by scraping movie detail pages  
- Visualize ratings distribution or trends by year  
- Build a basic recommender system using scraped data

---




