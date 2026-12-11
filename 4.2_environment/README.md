
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
Google. In 2025 Google cut operational emissions (Scope 1 + Scope 2 market-based) by 2% even though electricity demand rose 37% [1][3], but its supply-chain emissions grew 25% and water consumption rose 34% to 10.9 billion gallons [3][4]. The most impactful improvement is publishing location-based (LB) Scope 2 and hourly carbon-free energy (CFE) data per region, because market-based figures hide where and when the grid is dirty.

Instagram / Meta. Instagram does not report separately; its footprint sits inside Meta's, where market-based Scope 1 + 2 emissions are tiny (about 44 kt) while LB Scope 2 is 7.84 Mt and value-chain emissions rose 45% to 11.8 Mt [9]. The most impactful improvement is default carbon-aware scheduling of non-urgent background work (video processing, offline ML jobs), because a large share of that work can wait for cleaner hours without users noticing [11].

---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
Energy: Electricity demand grew 37% year on year, Google's largest load growth ever [1][3]. Data-centre electricity reached about 42 TWh (+38.4%) [5]. Fleet-wide PUE was 1.09 [3].
Scope 1 + 2 (market-based, "operational emissions"): about 2.9 MtCO₂e, down 2% from 2024 [6]. Electricity-related emissions fell 3%, compared with a 12% fall the year before [4].
Scope 3: supply-chain emissions grew 25%, driven by AI hardware, data-centre construction (about 2.3 MtCO₂e in 2025) and Asia-Pacific manufacturing grids [3]. Scope 3 is roughly 80% of the total footprint [6].
Clean power: 100% of annual electricity matched with renewable purchases (ninth year running) and a record 12 GW of new clean-energy agreements signed in 2025 [2][3]. But the hourly CFE share across data centres slipped from 66% to 65% [5].
Water: consumption rose 34% to 10.9 billion gallons [4]; replenishment projects returned about 7.7 billion gallons, about 78% of freshwater consumption, against a 2030 goal to replenish more than is consumed [2]. Google does not headline a WUE figure in the sources reviewed here.

### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions multiply electricity use by the average emission factor of the grid where it is consumed, ignoring contracts; market-based (MB) emissions also count the clean-energy certificates and PPAs the company has bought [7]. For engineering decisions (which region, which hour) LB is the right view because it reflects what the local grid physically emits at that time; MB is better for corporate Scope 3 inventories [7]. Google Cloud's Carbon Footprint tool reports both: LB uses hourly emission factors, MB uses annual ones, and Google states the hourly LB data is more suitable for optimising workload location and timing [7]. For new workloads, Google advises choosing regions with high CFE scores [8].

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Siting is a three-way trade-off between latency, grid carbon and water. Data centres are often built where electricity is cheapest or grid connections are fastest, not where the grid is cleanest, and Google itself says its AI buildout is "accelerating faster than the grid is decarbonizing" [1]. Cooling adds a second trade-off: evaporative (water) cooling is more energy-efficient, so it lowers electricity use and emissions on carbon-heavy grids but raises water use, whereas air cooling saves water but needs more electricity. Google says it will keep using water cooling in some geographies for efficiency and accepts that this increases its water footprint, so it assesses each watershed first [16]. Its new owned site in Horndal, Sweden is being designed as air-cooled instead [2]. Water risk is also local and seasonal: consumption concentrated on hot, high-load days can stress a watershed even when the annual total looks acceptable, which annual replenishment percentages do not show.

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
Scope 1 + 2 (MB): 44,416 tCO₂e (Scope 1: 33,555; Scope 2 MB: 10,861), about 27% below the 2021 baseline of 60,735 t; target is −42% by 2031 [9][12].
Scope 2 (LB): rose from 5.97 Mt to 7.84 Mt (+31%) [9]. Meta reports about 99% of electricity comes from the grid [13].
Value chain: net emissions rose 45% to 11.8 MtCO₂e; Scope 3 is about 99% of the total and now about double the 2021 baseline Meta pledged not to exceed by 2031 [9][12].
Clean energy: 100% of electricity matched with clean/renewable energy for a sixth year; 30+ GW contracted, 10+ GW in 2025 alone [9][10].

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
Instagram's load is mainly serving and processing video and images (feeds, Reels, Stories) plus machine-learning recommendation and ranking, with part of this work interactive and part background. Meta has not published a per-app workload split, so this breakdown is an assumption. Interactive requests (loading a feed) must stay near the user, but background work such as video transcoding, analytics and offline model training can be delayed. Meta's own Carbon Explorer study found that deferring flexible computation can cut operational carbon (1–22% depending on region), and that the extra servers needed are justified when about 40% of workloads are flexible [11]. Google's production system does the same: it sets hourly capacity limits so that "temporally flexible" work (e.g. video processing) runs in cleaner hours while finishing within 24 hours [14]. Benefits are smaller on grids with little carbon variation [15], so the approach should target regions with high hourly variability.
### 3.3 Water awareness (3–5 sentences)
Meta operates its own data centres and reports a data-centre WUE of 0.14 L/kWh, a 26% improvement year on year, and 2.9 billion gallons restored to high- and medium-stress regions since 2017 [10]. Its goal is to restore 200% of water consumed in high-stress regions and 100% in medium-stress regions by 2030 [12]. Peak-day and site-level water use are not shown in the summaries reviewed, so Meta should publish site-level WUE and water use on the hottest days, since fleet averages hide local stress.

## 4) Two concrete recommendations (≈150–200 words total)
For Google (operator): In next year's report, publish LB Scope 2 by region and hourly CFE per region (not only a fleet-wide 65% average), plus WUE and peak-day water use for each campus. Extend the existing flexible-load system into customer-facing "carbon-aware job slots" in Cloud, defaulting batch jobs to low-LB-intensity hours. This is feasible now because the Carbon Footprint tool already has hourly LB data [7][14].  
-For Instagram / Meta (platform): Make carbon-aware scheduling the default for non-urgent work (transcoding backlogs, offline ML training and analytics), with a 24-hour completion deadline so users see no change [11][14]. Report LB Scope 2 and WUE by site alongside the market-based figures, so the 722× gap between the two views is visible and tracked.

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
