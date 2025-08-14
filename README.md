# Email-Scraping.-
This project automates email extraction from public business websites using Python, Selenium, BeautifulSoup, and regex. It supports cleaning, deduplication, typo correction, and structured Excel output, enabling efficient collection of verified contact data for research, marketing, and networking purposes while respecting robots.txt rules.


# Email Scraping Automation

## Overview
This project provides an automated solution for scraping emails from public business websites. Using Selenium, BeautifulSoup, and regex, it collects, cleans, and organizes contact details into an Excel file, while respecting robots.txt to ensure ethical web scraping.

## Features
- Automated website navigation with Selenium
- Email extraction using regex patterns
- Data cleaning, deduplication, and typo correction
- Export results to Excel format
- Compliance with robots.txt guidelines
- Support for multiple business page types (Facebook, Instagram, LinkedIn, Twitter/X)

## Requirements
- Python 3.8+
- selenium
- beautifulsoup4
- requests
- pandas
- openpyxl

## Installation
```bash
# Clone this repository
git clone https://github.com/yourusername/email-scraper.git

# Navigate to the folder
cd email-scraper

# Install dependencies
pip install -r requirements.txt
```
Usage
```
1. Add your target websites to the business_urls list:
business_urls = [
    "https://www.tesla.com",
    "https://www.airbnb.com",
    "https://www.shopify.com",
    ...
]

2. Run the script
python emailScraping.py

```
The results will be saved to scraped_emails.xlsx with columns:

* Company
* Website
* Email(s)
* ound At Page

**License**

MIT License

Example Output
```
| Company Name | Website                                            | Email(s)                                              | Found At Page                                      |
| ------------ | -------------------------------------------------- | ----------------------------------------------------- | -------------------------------------------------- |
| Tesla        | [https://www.tesla.com](https://www.tesla.com)     | [annually@editions.dev](mailto:annually@editions.dev) | [https://www.tesla.com](https://www.tesla.com)     |
| Airbnb       | [https://www.airbnb.com](https://www.airbnb.com)   | [annually@editions.dev](mailto:annually@editions.dev) | [https://www.airbnb.com](https://www.airbnb.com)   |
| Shopify      | [https://www.shopify.com](https://www.shopify.com) | [annually@editions.dev](mailto:annually@editions.dev) | [https://www.shopify.com](https://www.shopify.com) |


```
**Insights**

* The script can extract and clean hundreds of valid business emails in a single run.

* Cleaning and deduplication significantly improve the quality of results.

* Social media business pages often contain emails that are not listed on the main website.

* Following robots.txt ensures ethical scraping and avoids legal issues.

**Use-case Examples**

* Lead Generation — Build a verified contact list for marketing/outreach.

* Market Research — Collect contact points across competitors and partners.

* Recruitment — Find HR or hiring manager emails quickly.

* Data Verification — Cross-check and enrich existing email datasets.

**Conclusion** 

* This scraper provides a reliable and automated way to collect business emails from public sources. 

* With proper configuration and ethical use, it can save hours of manual research and help you maintain a clean, validated contact database.
