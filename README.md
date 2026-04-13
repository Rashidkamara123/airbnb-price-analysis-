# 🏠 Airbnb Price Analysis — Global Markets 2023–2024

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Statistical%20Analysis-8CAAE6?logo=scipy&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Heatmap-4c72b0)
![Status](https://img.shields.io/badge/Status-Complete-FF5A5F)

---

## 📊 Project Overview

A comprehensive Airbnb pricing analysis across **12,000 listings**, **15 global cities**, and **6 market tiers** — examining what drives nightly prices, how amenities affect rates, seasonal price patterns, and which markets offer the best traveler value.

This project mirrors analytics done at **Airbnb, Expedia, Booking.com, and travel intelligence platforms** — understanding pricing dynamics, host optimization opportunities, and traveler behavior across global short-term rental markets.

---

## 🔑 Key Findings

| Metric | Value |
|---|---|
| Listings Analyzed | 12,000 |
| Cities | 15 across 3 market tiers |
| Avg Nightly Price | ~$130/night |
| Pool Premium | +18% vs no pool |
| Superhost Premium | +8% vs regular host |
| Peak Month | July |
| Most Expensive City | New York (~$220/night) |
| Best Value City | Chiang Mai (~$40/night) |

- **New York and London** are the most expensive markets — median prices nearly 5× Chiang Mai
- **Pool listings charge an 18% premium** — the highest amenity price driver
- **Superhost status adds ~8% to nightly rates** — maintaining it has direct revenue impact
- **Near Beach neighborhoods command the highest location premium** across all cities
- **Review score barely correlates with price (r ≈ 0.08)** — location and amenities drive rates more than ratings
- **July is peak season globally** — prices surge 20–25% above winter lows

---

## 📈 Dashboard Preview

![Airbnb Price Dashboard](airbnb_price_dashboard.png)

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python 3.10+** | Core language |
| **Pandas** | Listing-level data wrangling |
| **NumPy** | Synthetic market simulation |
| **Matplotlib** | 7-panel Airbnb-themed dashboard |
| **Seaborn** | City × Room Type price heatmap |
| **SciPy** | Correlation testing |
| **JupyterLab** | Development environment |

---

## 📁 Project Structure

```
airbnb-price-analysis/
│
├── airbnb_price_analysis.py     # Full analysis + dashboard
├── airbnb_price_dashboard.png   # Output: 7-panel dashboard
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation
```

---

## 🚀 How to Run

```bash
git clone https://github.com/Rashidkamara123/airbnb-price-analysis.git
cd airbnb-price-analysis

pip install -r requirements.txt
python airbnb_price_analysis.py
```

---

## 💡 Business Recommendations

**For Hosts:**
1. **Add a pool if your market allows** — The 18% price premium makes pool installation one of the highest-ROI property investments for short-term rentals
2. **Pursue Superhost status** — The 8% rate premium compounds over hundreds of nights per year into meaningful revenue uplift
3. **Price dynamically by season** — July commands 20–25% above January prices. Flat annual pricing leaves significant revenue on the table

**For Travelers:**
4. **Book shoulder season (April/May or September/October)** — Prices drop 10–15% vs peak summer without sacrificing experience quality
5. **Consider Tier 2 and Tier 3 cities** — Bali, Bangkok, and Chiang Mai offer premium experiences at a fraction of New York or London prices

**For Platforms:**
6. **Build a host pricing optimizer** — A real-time pricing recommendation tool using location, amenities, season, and demand signals could significantly increase host revenue and platform take rate

---

## 🔗 Connect

**Rashid Kamara** | Data Analyst | Colorado Springs, CO  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin)](https://www.linkedin.com/in/rashid-kamara-9363a8332/)
[![GitHub](https://img.shields.io/badge/GitHub-Rashidkamara123-181717?logo=github)](https://github.com/Rashidkamara123)  
📧 rrashid.kamara@gmail.com
