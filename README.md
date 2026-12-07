# selenium-mini-project
Croma Product Price Intelligence | Selenium & Power BI
An end-to-end product price intelligence project that collects product listings from Croma, cleans and analyses the extracted data with Python, and presents product-price comparisons in a Power BI dashboard.
Project Overview
This project demonstrates a web-scraping-to-business-intelligence workflow:
1. Extract product listing information from selected Croma product categories using Selenium.
2. Store product category, title, displayed price and product URL in a structured dataset.
3. Clean the extracted data using Pandas.
4. Analyse product prices and category-level summaries.
5. Visualise product-price patterns in Matplotlib/Seaborn and Power BI.
The project is intended to demonstrate practical skills in browser automation, data collection, data cleaning, exploratory analysis and dashboard development.
Problem Statement
Product listings across multiple retail categories contain useful information about product names and prices, but manually comparing many listings is time-consuming. This project automates the collection of selected Croma listing information and organises it into a dataset that can be explored through Python and Power BI.

The analysis focuses on questions such as:
- What product listings can be collected from the selected categories?
- What is the average listed price by category?
- How many products are available in each category in the cleaned sample?
- Which listed product has the highest price within each analysed category?
- How are product prices distributed across price ranges?
- How can the collected product information be presented in a dashboard?
Technology Stack
Tool / Library	Purpose
Python	Main programming language
Selenium	Browser automation and product-listing extraction
Chrome WebDriver	Browser controlled by Selenium
webdriver-manager	ChromeDriver installation/management
Pandas	Dataset creation, cleaning and analysis
Matplotlib	Plotting
Seaborn	Statistical visualisation
Jupyter Notebook	Interactive development and analysis
Microsoft Power BI	Interactive product-price dashboard


Data Collection
The notebook uses Selenium with Chrome to visit these Croma category listing pages:
Category	Listing page
Mobiles	https://www.croma.com/mobiles-smartphones/c/1
Laptops	https://www.croma.com/laptops/laptops/c/1111
Televisions	https://www.croma.com/televisions/c/63
Refrigerators	https://www.croma.com/home-appliances/refrigerators/c/5
Air Conditioners	https://www.croma.com/home-appliances/air-conditioners/c/3
Washing Machines	https://www.croma.com/home-appliances/washing-machines/c/4


For each listing page, the scraper attempts to collect:
- Category — selected product category
- Title — product title
- Price — displayed price text
- Link — product page URL
The notebook uses CSS selectors to locate product cards and product title/price elements. It waits for page content and scrolls to the bottom before reading listing cards.
Scraping code (core approach)
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
import pandas as pd
import time

options = webdriver.ChromeOptions()
options.add_argument("--start-maximized")

driver = webdriver.Chrome(
    service=Service(ChromeDriverManager().install()),
    options=options
)

category_links = {
    "Mobiles": "https://www.croma.com/mobiles-smartphones/c/1",
    "Laptops": "https://www.croma.com/laptops/laptops/c/1111",
    "Televisions": "https://www.croma.com/televisions/c/63",
    "Refrigerators": "https://www.croma.com/home-appliances/refrigerators/c/5",
    "Air Conditioners": "https://www.croma.com/home-appliances/air-conditioners/c/3",
    "Washing Machines": "https://www.croma.com/home-appliances/washing-machines/c/4"
}

all_data = []

for category, url in category_links.items():
    driver.get(url)
    time.sleep(5)
    driver.execute_script(
        "window.scrollTo(0, document.body.scrollHeight);"
    )
    time.sleep(4)

    products = driver.find_elements(
        By.CSS_SELECTOR, "li.product-item"
    )

    for product in products:
        try:
            title = product.find_element(
                By.CSS_SELECTOR, "h3.product-title"
            ).text
        except:
            title = "N/A"

        try:
            price = product.find_element(
                By.CSS_SELECTOR, "span.new-price"
            ).text
        except:
            try:
                price = product.find_element(
                    By.CSS_SELECTOR, "span.amount"
                ).text
            except:
                price = "N/A"

        try:
            link = product.find_element(
                By.TAG_NAME, "a"
            ).get_attribute("href")
        except:
            link = "N/A"

        all_data.append({
            "Category": category,
            "Title": title,
            "Price": price,
            "Link": link
        })

driver.quit()

df = pd.DataFrame(all_data)
df.to_csv("croma_all_categories.csv", index=False)
Data Cleaning & Preprocessing
The notebook performs the following operations:
1. Checks the dataset structure using df.info().
2. Checks missing values using df.isnull().sum().
3. Removes rows where Title, Price or Link is marked as N/A.
4. Removes the Indian Rupee symbol and commas from the Price column.
5. Converts Price from text to an integer.
6. Saves the cleaned data as croma_cleaned_products.csv.
df = df[
    (df["Title"] != "N/A") &
    (df["Price"] != "N/A") &
    (df["Link"] != "N/A")
]

df["Price"] = df["Price"].str.replace(
    "₹", "", regex=False
)
df["Price"] = df["Price"].str.replace(
    ",", "", regex=False
)

df["Price"] = df["Price"].astype(int)

df.to_csv("croma_cleaned_products.csv", index=False)
Dataset Snapshot
The saved notebook output reports:
- 68 cleaned product records
- 4 categories represented in the cleaned sample
- 4 columns: Category, Title, Price and Link
- No missing values reported by df.isnull().sum() after cleaning
The notebook's category count output is:
Category	Cleaned product count
Mobiles	21
Refrigerators	21
Air Conditioners	21
Televisions	5
Total	68


The notebook's initial scraping log reports product cards detected as follows: Mobiles 21, Laptops 1, Televisions 6, Refrigerators 21, Air Conditioners 21 and Washing Machines 1. The cleaned output does not retain all six categories. This indicates that the extracted/cleaned sample is incomplete for Laptops and Washing Machines, and the final analysis should be interpreted as a sample rather than a complete Croma catalogue.
Exploratory Data Analysis
The notebook includes these analyses:
1. Average Price by Category
df.groupby("Category")["Price"].mean()
Saved notebook output:
Category	Average listed price
Air Conditioners	₹82,777.95
Televisions	₹39,991.80
Mobiles	₹30,004.67
Refrigerators	₹16,267.90


These are arithmetic averages of the cleaned product sample, not market-wide average prices.
2. Product Count by Category
df["Category"].value_counts()
Used to compare the number of retained product records in each category.
3. Highest-Priced Product by Category
df.loc[
    df.groupby("Category")["Price"].idxmax()
]
The saved notebook output identifies the highest-priced row in each retained category. The output includes a Microsoft Surface Pro 11th Edition under Air Conditioners, which is a category-label/data-quality mismatch and should be corrected before drawing category-level conclusions.
4. Average Price Visualisation
The notebook uses a Seaborn bar plot to compare mean price by category:
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(10, 6))
sns.barplot(
    data=df,
    x="Category",
    y="Price",
    estimator="mean"
)
plt.title("Average price by category")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
Power BI Dashboard
The supplied Power BI file is selenium projects.pbix. Its report layout contains four visuals based on the croma_cleaned_products table:
1. Column chart — Sum of Price by Category, with product Title as series. Compares aggregated listed prices across categories and product titles.
2. Clustered column chart — Sum of Price by Price Bins. Groups prices into bins to show price distribution.
3. Clustered column chart — Sum of Price by Title. Compares listed prices across product titles.
4. Table visual — Title, Sum of Price and Link. Provides a product-level listing view with product URLs.
The dashboard uses the cleaned product dataset created by the notebook. Open the .pbix file in Power BI Desktop to interact with the original report.
Key Findings & Interpretation
- The cleaned notebook sample contains 68 product records across four retained categories.
- Air Conditioners have the highest average listed price in the notebook output, followed by Televisions, Mobiles and Refrigerators.
- Mobiles, Refrigerators and Air Conditioners each have 21 retained records; Televisions has 5.
- A product-category mismatch is present in the highest-priced product output: a Microsoft Surface Pro is assigned to Air Conditioners.
- The notebook's initial scrape log and final cleaned sample differ, so the collected records should not be treated as a complete catalogue or a live market snapshot.
Limitations & Responsible Use
- The scraper uses fixed waits (time.sleep) and CSS selectors. Website changes, dynamic loading, pagination, lazy loading or anti-bot controls may affect extraction.
- The notebook scrolls to the bottom once; it does not implement a robust multi-page pagination strategy.
- The saved notebook output shows only 68 cleaned records and four retained categories, despite six categories being configured.
- Category labels should be validated against product titles before category-level conclusions are made.
- Prices are point-in-time observations and can change. They should not be treated as guaranteed current prices.
- Use automated collection responsibly and follow the website's terms, access rules and applicable policies.
How to Run the Project
1. Clone the repository
git clone YOUR_GITHUB_REPOSITORY_URL
cd Croma-Product-Price-Intelligence
2. Install dependencies
pip install selenium webdriver-manager pandas matplotlib seaborn jupyter
3. Start Jupyter Notebook
jupyter notebook
4. Run the notebook
Open Selenium.ipynb and execute the cells in order. Chrome must be installed. The notebook uses webdriver-manager to obtain a compatible ChromeDriver.

The notebook writes:
- croma_all_categories.csv
- croma_cleaned_products.csv
5. Open the Power BI dashboard
Open selenium projects.pbix in Power BI Desktop. Ensure the PBIX data source points to the correct cleaned CSV file if Power BI prompts for a source path.
Repository Structure
Croma-Product-Price-Intelligence/
│
├── Selenium.ipynb
├── selenium projects.pbix
├── croma_all_categories.csv
├── croma_cleaned_products.csv
├── README.md
│
└── reports/
    ├── selenium_croma_project_report.pdf
    └── selenium_croma_project_report.html
Future Enhancements
- Implement explicit waits instead of fixed sleep intervals.
- Add pagination and robust lazy-loading support.
- Improve exception handling and logging.
- Validate product categories using product titles.
- Capture brand, ratings, discounts and availability where permitted and reliably available.
- Schedule periodic collection to compare price changes over time.
- Add slicers and KPI cards to the Power BI report.
- Create price-distribution and category-level comparison measures.
Skills Demonstrated
- Python
- Selenium Web Automation
- Web Scraping
- Chrome WebDriver
- Pandas Data Cleaning
- Exploratory Data Analysis
- Matplotlib & Seaborn
- Microsoft Power BI
- Data Visualisation
- Business Intelligence
Project Documentation
A detailed project report is available in the reports/ folder:
- selenium_croma_project_report.pdf
- selenium_croma_project_report.html
The report documents the scraping workflow, data preparation, analytical outputs, Power BI visuals, findings and limitations.
Project: Croma Product Price Intelligence
Primary technologies: Python, Selenium, Pandas, Matplotlib, Seaborn and Power BI
