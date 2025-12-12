# Patreon Analytics Scraper
> Patreon Analytics Scraper collects structured insights about top Patreon creators, turning raw public data into clear, actionable analytics. It helps teams understand earnings, membership trends, and growth signals without manual research. Built for accuracy and consistency, it supports data-driven decisions around the creator economy.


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
  If you are looking for <strong>patreon-analytics</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed analytics for leading Patreon creators and organizes them into a clean, analysis-ready format.
It solves the problem of fragmented, time-consuming creator research by centralizing key metrics in one dataset.
It’s designed for analysts, marketers, investors, and teams tracking the creator economy.

### Creator Economy Insights
- Tracks earnings and member counts across top creators
- Captures short-term and historical growth changes
- Normalizes ranking data for easy comparison
- Includes timestamps for trend and time-series analysis

## Features
| Feature | Description |
|----------|-------------|
| Multiple ranking views | Supports rankings by paid members, free members, earnings, and growth rate. |
| Earnings analytics | Captures monthly earnings with currency and period context. |
| Membership metrics | Separates paid and free member counts for clarity. |
| Growth tracking | Includes change metrics over defined historical periods. |
| Creator metadata | Extracts name, description, profile image, and direct Patreon URL. |
| Structured output | Produces clean, consistent records ready for analysis or storage. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| creatorName | Name of the Patreon creator or campaign. |
| description | Short description of the creator’s content. |
| profileImage | URL to the creator’s profile image. |
| creatorUrl | Direct link to the creator’s Patreon page. |
| scrapedAt | Timestamp indicating when the record was collected. |
| statistics.earnings.amount | Monthly earnings amount. |
| statistics.earnings.currency | Currency of reported earnings. |
| statistics.earnings.period | Earnings period, typically monthly. |
| statistics.paidMembers | Number of active paid members. |
| statistics.change | Historical change metrics for earnings and members. |

---
## Example Output

    [
      {
        "creatorName": "the yard",
        "description": "Creating a podcast",
        "profileImage": "https://c10.patreonusercontent.com/4/patreon-media/p/campaign/6742942/ac9df56840454ad49fccba1f44c2b1fa/4.jpg",
        "creatorUrl": "https://www.patreon.com/theyard",
        "scrapedAt": "2024-12-12T07:52:25.642Z",
        "statistics": {
          "earnings": {
            "amount": 239344,
            "currency": "USD",
            "period": "monthly"
          },
          "paidMembers": 36292,
          "change": {
            "earnings": 11517,
            "members": 969,
            "period": "3 month change"
          }
        }
      }
    ]

---
## Directory Structure Tree

    Patreon Analytics/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── rankings.py
    │   │   └── creator_stats.py
    │   ├── processors/
    │   │   ├── normalizer.py
    │   │   └── trends.py
    │   ├── utils/
    │   │   ├── dates.py
    │   │   └── helpers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── samples/
    │   │   └── creators.sample.json
    │   └── outputs/
    │       └── latest.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Market analysts** use it to compare top creators, so they can spot revenue and membership trends faster.
- **Content strategists** use it to study growth patterns, so they can refine audience and monetization strategies.
- **Investors** use it to evaluate creator performance, so they can assess opportunities in the creator economy.
- **Agencies** use it to benchmark clients against peers, so they can justify strategy and pricing decisions.

---
## FAQs
**What ranking types are supported?**
The scraper supports rankings by paid members, free members, total earnings, and growth rate, allowing flexible analysis depending on your goals.

**How often is the data updated?**
Each run captures current rankings and metrics, with timestamps included so you can track freshness and changes over time.

**Does it include historical comparisons?**
Yes, change metrics are included to show earnings and member growth over defined periods, enabling trend analysis.

**Are all creator details always available?**
Some creators limit public information, so certain optional fields may be missing depending on availability.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes several hundred creator profiles per run with consistent field coverage.

**Reliability Metric:** Maintains a high success rate across ranking categories with stable repeat runs.

**Efficiency Metric:** Optimized resource usage keeps runtime predictable even as ranking depth increases.

**Quality Metric:** Data completeness remains high, with normalized fields ready for direct analysis.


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
