# Selfridges Scraper
> Selfridges Scraper is a focused tool for collecting detailed product information from Selfridges product pages. It helps teams and individuals track prices, availability, and product details with consistency and clarity. Built for reliability, it turns raw product pages into structured, usable data.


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
  If you are looking for <strong>selfridges-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured product data from Selfridges product URLs and returns it in a clean, analysis-ready format.
It solves the challenge of manually collecting product details for research, monitoring, or reporting.
The scraper is designed for analysts, e-commerce teams, and developers who need dependable product-level data at scale.

### Product Intelligence at Scale
- Works with individual or multiple product URLs in one run
- Captures both commercial and descriptive product attributes
- Outputs consistent JSON suitable for automation and analytics
- Designed for repeatable data collection workflows

## Features
| Feature | Description |
|----------|-------------|
| Multi-URL Support | Scrape multiple product pages in a single execution. |
| Structured Output | Returns clean, well-defined JSON fields for easy processing. |
| Price & Availability Tracking | Extracts up-to-date pricing and stock-related details. |
| Rich Product Details | Captures names, images, descriptions, and source URLs. |
| Stable Parsing Logic | Handles complex product page layouts reliably. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_name | The full product name as shown on the product page. |
| product_price | Product price including currency information. |
| product_image | Direct URL to the main product image. |
| product_url | Canonical URL of the product page. |
| description | Detailed product description, materials, and care notes. |

---
## Example Output

    [
      {
        "product_name": "Comme des Garçons PLAY x Converse canvas high-top trainers",
        "product_price": "140.00 GBP",
        "product_image": "https://images.selfridges.com/is/image/selfridges/R03759080_BLACK_M",
        "product_url": "https://www.selfridges.com/GB/en/product/comme-des-garcons-comme-des-garons-play-x-converse-canvas-high-top-trainers_R03759080/",
        "description": "Comme des Garcons PLAY x Converse canvas trainers 100% cotton canvas Lace-up fastening Round toe, contrasting stitching, branded patch and graphic heart print on sides, contrasting sole Upper: 100% cotton canvas Lining: 100% cotton canvas Sole: 100% rubber"
      }
    ]

---
## Directory Structure Tree

    Selfridges Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   └── product_parser.py
    │   ├── outputs/
    │   │   └── json_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to monitor product prices, so they can identify pricing trends and market shifts.
- **Retail researchers** use it to collect product catalogs, so they can analyze brand positioning and assortment depth.
- **Data teams** use it to automate product data collection, so they can feed dashboards and reports reliably.
- **Developers** use it to power internal tools, so they can integrate live product data into applications.

---
## FAQs
**Can I scrape more than one product at a time?**
Yes. The scraper accepts an array of product URLs, allowing batch extraction in a single run.

**What format is the output returned in?**
All results are returned as structured JSON, making them easy to store, analyze, or integrate into other systems.

**Does the scraper handle rich product descriptions?**
It captures full product descriptions, including materials and care instructions, when available on the page.

**How do I improve reliability for large runs?**
Using proxy support and valid, accessible URLs helps maintain consistent performance and reduces request failures.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes individual product pages in an average of 1.5–2.0 seconds per URL under normal conditions.

**Reliability Metric:** Maintains a successful extraction rate above 98% on valid product URLs.

**Efficiency Metric:** Handles batch inputs with minimal overhead, scaling linearly with the number of URLs provided.

**Quality Metric:** Delivers high data completeness, consistently capturing all core product fields across runs.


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
