# Forge Global Scraper
> Forge Global Scraper collects structured intelligence on private companies, funding activity, and IPO pipelines from Forge Global. It helps teams track valuations, investors, and market signals in one consistent, machine-readable dataset.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>forge-global-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Forge Global Scraper is built to extract detailed private market and pre-IPO information at scale. It turns scattered company pages and financial disclosures into clean, structured data that’s easy to analyze and integrate.

This project is designed for investors, analysts, and research teams who need reliable visibility into private companies and upcoming IPOs without manual tracking.

### Private Market Intelligence at Scale
- Extracts structured profiles for private and pre-IPO companies
- Captures funding rounds, valuations, and share class details
- Tracks leadership, investors, and related portfolio companies
- Aggregates recent financial and press coverage
- Monitors IPO pipeline and filing status updates

## Features
| Feature | Description |
|----------|-------------|
| Company profile extraction | Collects core company details including sector, founding year, valuation, and funding totals. |
| Funding history tracking | Extracts funding rounds, tender offers, and secondary transactions with financial terms. |
| Investor mapping | Identifies key investors and maps their broader investment portfolios. |
| Leadership monitoring | Captures founders, executives, and board members when available. |
| News aggregation | Pulls recent financial and press coverage with sources and timestamps. |
| IPO calendar insights | Tracks IPO status, estimated dates, exchanges, and related news. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| company | Company name as listed on Forge Global. |
| url | Direct link to the company profile page. |
| description | Business overview and operational focus. |
| website | Official company website. |
| sector | Primary industry sector classification. |
| subsector | More specific industry categorization. |
| founded | Year the company was founded. |
| total_funding | Total capital raised across all rounds. |
| post_money_valuation | Latest reported post-money valuation. |
| fundings | Detailed list of funding rounds and transactions. |
| peoples | Founders, executives, and leadership roles. |
| investors_other_investments | Portfolio companies linked to each investor. |
| news | Recent press and financial news coverage. |
| similar_companies | Related companies in the same market segment. |
| ipo_calendar | IPO status, exchange, ticker, and timeline data. |

---
## Example Output

    {
      "company": "OpenAI Stock",
      "url": "https://forgeglobal.com/openai_stock/",
      "sector": "Enterprise Software",
      "subsector": "Data Intelligence",
      "founded": "2015",
      "total_funding": "$14.7B",
      "post_money_valuation": "$157B",
      "fundings": [
        {
          "funding_date": "10/02/2024",
          "share_class": "Funding Round",
          "amount_raised": "$6.6B",
          "post_money_valuation": "$157B",
          "conversion_ratio": "1.0x"
        }
      ],
      "peoples": [
        { "name": "Sam Altman", "title": "CEO and Co-Founder" }
      ]
    }

---
## Directory Structure Tree

    Forge Global Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── company_profiles.py
    │   │   ├── funding_history.py
    │   │   ├── ipo_calendar.py
    │   │   └── news_parser.py
    │   ├── processors/
    │   │   ├── normalize.py
    │   │   └── validators.py
    │   ├── exporters/
    │   │   └── json_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── samples/
    │   │   └── openai.sample.json
    │   └── outputs/
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Venture capital firms** use it to monitor private company valuations, so they can spot investment opportunities earlier.
- **Investment banks** use it to track IPO pipelines, helping them prepare advisory and underwriting strategies.
- **Equity analysts** use it to consolidate private market data, improving valuation models and coverage.
- **Market research teams** use it to analyze sector trends, enabling better competitive intelligence.
- **Fintech platforms** use it to automate private market data feeds for dashboards and analytics.

---
## FAQs
**Is this scraper suitable for large-scale data collection?**
Yes. It’s designed to handle high-volume extraction across thousands of company profiles while maintaining consistent output structure.

**What output format does it generate?**
All extracted data is structured as JSON, making it easy to store, analyze, or integrate into existing pipelines.

**Does it include historical funding data?**
Yes. The scraper captures historical funding rounds, tender offers, and secondary transactions when available.

**Can it track IPO status changes over time?**
Yes. IPO calendar data includes status, estimated dates, exchanges, and related news updates.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes several hundred company profiles per hour under standard configurations.

**Reliability Metric:** Maintains a high success rate with automated retries on transient failures.

**Efficiency Metric:** Optimized data parsing minimizes redundant requests and reduces resource usage.

**Quality Metric:** Delivers high data completeness across company profiles, funding records, and IPO fields.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
