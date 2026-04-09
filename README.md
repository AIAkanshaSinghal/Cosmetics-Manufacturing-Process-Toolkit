# U.S. Ultra-Low-Cost Airline Industry — Supply Chain & Strategic Game Analysis

**Submitted by:** Akansha Singhal  
**Submitted to:** Dr. Nur Ozaltin
**Course:** ISE 511 – Supply Chain Economics and Decision Making, North Carolina State University  
**Term:** Fall 2025  

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Project Overview

This project examines **strategic decision-making and supply chain collaboration** in the U.S. ultra-low-cost carrier (ULCC) segment. The focus is on Spirit Airlines and Frontier Airlines as the primary ULCCs, and Airbus as the aircraft supplier. The project applies **game theory, financial modeling, and operational data** to analyze how supply chain contracts and fleet acquisition strategies influence competitive dynamics, profitability, and market share.

The project is structured in multiple parts:

1. Industry background and market overview  
2. Dynamic supplier–firm game between Airbus and Spirit Airlines  
3. Static competitive pricing game between Spirit and Frontier  
4. Coordination contract analysis and its impact  
5. Updated competition outcomes post-collaboration  

---

## Industry Background

The U.S. airline industry is one of the largest transportation sectors globally. It carried **over 900 million passengers annually pre-COVID** and generates more than **$250 billion in revenue**. Within this, ULCCs have grown rapidly due to **low fares, simplified fleets, and high aircraft utilization**.  

- **Spirit Airlines:** Largest U.S. ULCC, headquartered in Dania Beach, Florida. Fleet: all Airbus A320 family. 2025 revenue: ~$3.8B, net loss: ~$2.76B. ([Sahm Capital](https://www.sahmcapital.com/news/content/spirit-airlines-fy-2025-net-loss-widens-to-usd-276-billion-as-total-operating-revenues-fall-227-to-usd-38-billion-2026-03-17?utm_source=chatgpt.com))  
- **Frontier Airlines:** Major ULCC, fleet: Airbus A320 family and A321neo. 2024 revenue: ~$3.8B, 2025 Q3 revenue: $886M with a net loss of $77M. ([Frontier IR](https://ir.flyfrontier.com/news-releases/news-release-details/frontier-airlines-reports-third-quarter-2025-financial-results?utm_source=chatgpt.com))  

**ULCC Market Segmentation:**

| Segment | Example Carriers |
|---------|-----------------|
| Ultra-Low-Cost (ULCC) | Spirit, Frontier, Allegiant |
| Low-Cost (LCC) | Southwest, JetBlue |
| Legacy | Delta, United, American |
| Regional | SkyWest, Republic, Mesa |

---

## Part 1: Dynamic Supplier–Firm Game (Airbus & Spirit)

### Players and Actions

- **Airbus (Supplier):** E = Early delivery at higher price, L = Late delivery at lower price  
- **Spirit Airlines (Firm):** A = Aggressive expansion (order 20 aircraft), M = Moderate expansion (order 10 aircraft)  

### Normal-Form Payoff Matrix (in million USD)

|          | Spirit A | Spirit M |
|----------|----------|----------|
| Airbus E | 300, 200 | 150, 100 |
| Airbus L | 200, 100 | 100, 50  |

**Analysis:**

- **Spirit’s best response:** Always A (aggressive expansion)  
- **Airbus’s best response:** Always E (early delivery offer)  
- **Nash Equilibrium:** (E, A) → Payoff: Airbus $300M, Spirit $200M  

This shows Spirit maximizes growth with early aircraft, while Airbus benefits from predictable orders.

---

## Part 2: Static Competitive Pricing Game (Spirit vs. Frontier)

### Players and Strategies

- **Spirit Airlines & Frontier Airlines:** A = Aggressive expansion & low fares, M = Moderate expansion & stable fares  

### Payoff Matrix (expected annual profit in million USD)

|            | Frontier A | Frontier M |
|------------|------------|------------|
| Spirit A   | 140, 140   | 200, 80    |
| Spirit M   | 80, 200    | 160, 160   |

**Analysis:**

- Both Spirit and Frontier have **dominant strategy A**  
- **Nash Equilibrium:** (A, A) → Payoff: Spirit $140M, Frontier $140M  
- Even though (M, M) is more profitable jointly, competitive incentives push both airlines to expand aggressively.

---

## Part 3: Coordination Contract (Spirit & Airbus)

To improve outcomes, a **Quantity Commitment + Early Slot Contract** is designed:

- **Early-Slot Reservation:** Guaranteed delivery of 15 aircraft per cycle  
- **Volume Commitment:** Spirit commits to minimum purchase  
- **Discount Component:** Price per aircraft reduced from $55M → $52M  

### New Payoffs

- Spirit payoff per aircraft: 65 – 52 = $13M → Total $195M  
- Airbus payoff per aircraft: 52 – 40 = $12M → Total $180M  

**Impact:** Reduces risk, improves joint profitability, stabilizes fleet expansion, and strengthens Spirit’s market position.

---

## Part 4: Updated Competition (Spirit vs. Frontier Post-Collaboration)

### Adjusted Payoff Matrix

|            | Frontier A | Frontier M |
|------------|------------|------------|
| Spirit A   | 155, 135   | 220, 165   |
| Spirit M   | 95, 70     | 165, 150   |

**Analysis:**

- Spirit now has cost advantage and guaranteed early delivery  
- Frontier faces a stronger competitor; Nash equilibrium remains (A, A)  
- Spirit’s payoff increases from 140 → 155, Frontier decreases from 140 → 135  

The collaboration **shifts competitive balance** while preserving equilibrium, demonstrating supply chain contracts’ strategic value.

---

## Operational Metrics

| Airline         | RASM (cents) | CASM (cents) | Fleet Composition |
|-----------------|--------------|--------------|-----------------|
| Spirit Airlines | 8.5–8.8      | 9.5–9.8      | Airbus A320 family |
| Frontier Airlines | 9.14–9.17  | 9.7–9.9      | Airbus A320/A321neo |

---

## Summary

- ULCCs operate in **thin-margin, highly competitive markets**  
- **Supply chain collaboration** (early delivery + volume commitment) improves profitability, reduces risk, and strengthens competitive position  
- Aggressive expansion remains dominant, but Spirit gains **structural advantage** post-Airbus collaboration  
- This analysis illustrates how **upstream supplier strategy impacts downstream market outcomes** in capacity-constrained industries.

---

## References

- [Spirit Airlines 2025 Financial Overview](https://www.sahmcapital.com/news/content/spirit-airlines-fy-2025-net-loss-widens-to-usd-276-billion-as-total-operating-revenues-fall-227-to-usd-38-billion-2026-03-17?utm_source=chatgpt.com)  
- [Frontier Airlines Q3 2025 Financial Reports](https://ir.flyfrontier.com/news-releases/news-release-details/frontier-airlines-reports-third-quarter-2025-financial-results?utm_source=chatgpt.com)  
- [ULCC Market Overview - Statista](https://www.statista.com/topics/2849/low-cost-carrier--lcc--market-in-the-united-states/?utm_source=chatgpt.com)  
- [Reuters - ULCC Competitive Analysis](https://www.reuters.com/business/ultra-low-cost-model-is-alive-well-frontier-airlines-ceo-says-2025-09-17/?utm_source=chatgpt.com)  
