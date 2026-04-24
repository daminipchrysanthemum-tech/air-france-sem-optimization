# ✈️ Air France SEM Optimization

A data-driven analysis of Air France's search engine marketing performance across Google, Yahoo, MSN, Overture, and Kayak — with publisher-by-publisher breakdowns, ROA calculations, and a budget reallocation strategy to maximize digital advertising ROI in the competitive U.S. market.

---

## 📌 Overview

Air France was running paid search campaigns across five major publishers simultaneously, but spending was not aligned with performance. This project evaluates each publisher using six key metrics, identifies where budget is being wasted, and delivers a concrete reallocation strategy to shift spend toward the highest-ROA channels.

---

## 📊 Key Performance Metrics

| Metric | Definition |
|--------|------------|
| CTR (Click-Through Rate) | Measures ad relevance and engagement |
| TCR (Transaction Conversion Rate) | Percentage of clicks that convert to bookings |
| CPC (Cost per Click) | Media cost divided by total clicks |
| CPB (Cost per Booking) | Media cost divided by total bookings |
| Revenue & Net Revenue | Ticket price × bookings, minus media cost |
| ROA (Return on Advertising) | (Revenue − Cost) / Cost |

---

## 📈 Publisher Performance Summary

| Publisher | Take Rate | Avg CPC | Conversion Rate |
|-----------|-----------|---------|-----------------|
| Yahoo-US | 0.17% | $2.00 | 1.83% |
| MSN-Global | 0.13% | $2.15 | 1.13% |
| MSN-US | 0.05% | $2.87 | 0.73% |
| Google-US | 0.08% | $2.38 | 0.41% |
| Google-Global | 0.05% | $2.22 | 0.43% |
| Overture-Global | 0.01% | $0.80 | 0.24% |
| Overture-US | 0.01% | $0.76 | 0.09% |

---

## 💰 ROA Detailed Breakdown (Normalized to 10,000 Clicks)

| Publisher | Bookings | Media Cost | Revenue | Net Revenue | ROA |
|-----------|----------|------------|---------|-------------|-----|
| **Kayak** | 208 | $3,567 | $233,694 | $230,127 | **6,450%** |
| Yahoo-US | 183 | $20,000 | $205,489 | $185,489 | 927% |
| MSN-Global | 113 | $21,500 | $126,900 | $105,400 | 490% |
| MSN-US | 73 | $28,700 | $82,000 | $53,300 | 186% |
| Google-Global | 43 | $22,200 | $48,289 | $26,089 | 117% |
| Google-US | 41 | $23,800 | $46,043 | $22,243 | 93% |
| Overture-Global | 24 | $8,000 | $26,952 | $18,952 | 237% |
| Overture-US | 9 | $7,600 | $10,107 | $2,507 | 33% |

> Average ticket price ~$1,123. Kayak actual clicks: 2,839 at $1.26 CPC.

---

## 🏆 Key Findings

**Kayak** is the standout performer — with a 7.32% conversion rate (4× higher than the best SEM engine), a $1.26 CPC (cheapest in the dataset), and a 6,450% ROA. It captures deep-funnel shoppers who are actively comparing fares, making it a fundamentally different channel from traditional SEM.

**Yahoo-US & MSN-Global** are the top SEM performers — strong conversion rates, moderate CPCs, and consistent profitability.

**Google** generates the most impressions but the highest CPC ($2.38) with below-average conversion (0.41%), resulting in the lowest ROA among active SEM channels.

**Overture** (US & Global) produces near-zero ROA. Even with the cheapest CPCs in the dataset, the conversion rates are so low that the channel actively destroys value.

---

## 🎯 Campaign Strategy by Publisher

**Google** — Branded and route-specific terms ("Air France flights to Paris"), position 2-3 for cost efficiency, Target ROAS bidding for branded + manual CPC with negative keywords for generic

**Yahoo-US** — Destination-focused campaigns ("Paris flights," "Europe flights Air France"), position 2-3, exact match to reduce waste

**MSN** — Geo-targeted routes ("LAX to Paris Air France"), position 1-2 for maximum CTR, phrase vs. exact match testing

---

## 💡 Key Recommendations

1. **Expand Kayak** — increase CPC bids on top routes, expand fare-class segmentation, boost exposure around key travel dates; target 25-50% spend increase
2. **Scale high-intent keywords** — route-specific and branded campaigns consistently outperform generic queries across all publishers
3. **Implement quadrant-based bidding** — High CTR + high conversion → scale; High CTR + low conversion → fix landing pages; Low CTR + high conversion → raise bids; Low CTR + low conversion → pause
4. **Phase out Overture entirely** — reallocate freed budget to Kayak, Yahoo, and MSN
5. **Optimize Google** — improve Quality Score, add aggressive negative keywords ("cheap flights," "Europe backpacking"), restructure toward route-specific campaigns

---

## 📁 Repository Structure

```
air-france-sem-optimization/
├── docs/
│   └── SEM_Optimization_Presentation.pdf    # Full analysis deck with charts and publisher breakdowns
└── README.md
```

---

[ITSS 4352 - SEM Optimization.pdf](https://github.com/user-attachments/files/27040583/ITSS.4352.-.SEM.Optimization.pdf)

---

## 👥 Team

ITSS 4352 — Spring 2025

Damini Putti · Siddharth Hariharan · Neha Barathimohan · Virinchi Vadlamudi
