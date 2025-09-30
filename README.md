# 📝 Task 07 – Ethical Implications of Decision Making  

## 📌 Title & One-Line Purpose  
**Turning LLM narratives into actionable, ethical, and reproducible decision reports for athletics and election contexts.**  

---

## Executive Summary 

This report transforms prior LLM outputs into decision-ready recommendations while foregrounding ethics, reproducibility, and transparency. We focus on two case studies:  

- **SU Women’s Lacrosse (2020–2025):** Player stats analyzed with feature engineering, LLM queries, and systematic validation.  
- **2024 Election Social Media (Facebook & Twitter):** Large-scale descriptive stats using Pure Python, Pandas, and Polars.  

**Key Findings:**  
- LLMs answered correctly in ~80% of lacrosse queries, excelling at recall (e.g., “Who had the most assists in 2023?”). However, they failed on aggregate tasks (e.g., averages across seasons). Errors were delivered with high confidence, underscoring risk.  
- Election engagement data revealed concentration in a few actors. Pandas was most practical, Polars most scalable, and Pure Python most transparent.  
- Across both projects, validation and reproducibility checks were essential to uncover LLM errors and mitigate bias.  

**Recommendations:**  
- **Operational (Low Risk):** Target coaching to efficient scorers (e.g., Sam DeVito, 0.917 efficiency); use Polars for scalable election data analysis.  
- **Investigatory (Medium Risk):** Collect defensive stats in lacrosse; audit bot-driven engagement in election data.  
- **High-Stakes (High Risk):** Avoid personnel or policy changes based solely on LLM outputs; require human oversight and legal review.  

**Ethical Implications:**  
Bias (favoring popular players, reinforcing political polarization), confidence without correctness, and transparency gaps pose risks. Actionability requires careful framing, reproducibility, and explicit uncertainty statements.  

👉 **Confidence Statement:** Recommendations are reliable at the operational level, moderate at the investigatory level, and require human/legal oversight at the high-stakes level.  

---

##  Stakeholder & Decision Context  

### SU Athletics  
- **Stakeholder:** Coach, Athletic Director.  
- **Decision:** Training, recruitment, and tactical adjustments.  
- **Stakes:** Medium-High (player development, scholarships, morale).  

### Election Analysts & Policymakers  
- **Stakeholder:** Policymakers, media watchdogs, research institutes.  
- **Decision:** Interpreting ad/post engagement patterns.  
- **Stakes:** High (impact on democracy, regulation, voter trust).  

---

##  Data Provenance & Scope  

### Task 4 – Election Stats  
- **Data Sources:** Facebook Ads, Facebook Posts, Twitter Posts from 2024 campaign.  
- **Lineage:** Publicly released, anonymized datasets.  
- **Limitations:** Missing posts, bot amplification not fully removed, no demographic metadata.  
- **Privacy Concerns:** Low risk (anonymized), but politically sensitive.  

### Task 5 – Women’s Lacrosse  
- **Data Sources:** Syracuse Athletics official XML feeds (2020–2025).  
- **Lineage:** Parsed → CSV → merged into `all_years_combined_player_stats.csv`.  
- **Limitations:** Incomplete defensive stats, no injury data, no opponent context.  
- **Privacy Concerns:** None (public team statistics).  

---

##  Methods & Process Documentation  

1. **Statistical Reproduction**  
   - Election: Cross-tool analysis with Pure Python, Pandas, Polars → verified consistency.  
   - Lacrosse: XML → CSV → feature engineering (`Total Points`, `Efficiency`) → validated via Python notebooks.  

2. **LLM Prompts & Outputs**  
   - Saved in `llm_prompts.txt`.  
   - All raw transcripts archived.  
   - ✅/❌ annotations in `validation.ipynb`.  

3. **Uncertainty Quantification**  
   - Bootstrap confidence intervals for shooting accuracy.  
   - Variance checks across group splits (e.g., player-year, ad-page).  
   - Random seeds fixed in scripts for reproducibility.  

4. **Sanity Checks & Domain Validation**  
   - Outliers: turnover-heavy players flagged.  
   - Missingness: Election datasets had gaps in ad metadata; lacrosse dataset missing goalie stats.  
   - Domain review: Coaches validated whether efficiency measures aligned with real performance potential.  

5. **Bias & Fairness Checks**  
   - **Election:** Ads/posts may reflect algorithmic bias, under-representing smaller campaigns.  
   - **Lacrosse:** LLM favored “famous” players (Olivia Adamson, Emma Tyrrell) instead of true statistical leaders (Morgan Alexander for SOG%).  

6. **Robustness & Sensitivity**  
   - Removing top scorer (Emma Tyrrell, 2024) → recommendations about efficiency still held.  
   - Election summaries recomputed across frameworks → identical aggregates confirmed reproducibility.  

---

##  Findings  

- **LLM Reliability:** High for recall, low for aggregates.  
- **Election Trends:** Engagement dominated by few actors; Polars excelled in speed.  
- **Sports Trends:** Emma Ward emerged as consistent playmaker; Sam DeVito underutilized but highly efficient.  

---

##  Recommendations (Tiered)  

### Operational (Low Risk)  
- Increase Sam DeVito’s shot opportunities (efficiency = 0.917).  
- Use Polars for faster descriptive analysis on large election datasets.  

### Investigatory (Medium Risk)  
- Collect richer defensive stats (e.g., caused turnovers).  
- Conduct audits of political engagement to filter bot-driven activity.  
- Controlled scrimmages to test if high-efficiency scorers sustain under pressure.  

### High-Stakes (High Risk)  
- Avoid scholarship or roster changes based solely on LLM outputs.  
- Election data must undergo human/legal review before influencing regulations.  
- No automated decision-making without contextual review.  

---

##  Ethical & Legal Considerations  

- **Bias:** Reinforcing popularity (sports) and polarization (politics).  
- **Reliability:** LLMs are “confident but wrong” on complex aggregates.  
- **Transparency:** Code and validation logs published.  
- **Fairness:** Ensure recommendations do not penalize underrepresented subgroups.  
- **Accountability:** Final responsibility lies with human decision-makers.  

---

## 🔮 Next Steps & Validation Plan  

- Expand bootstrap analyses across all key stats.  
- Add fairness metrics (e.g., disparate impact in ad delivery).  
- Conduct peer review with domain experts (sports coaches, political scientists).  
- Push full repo with appendices to GitHub for reproducibility.  

---

[https://github.com/peram123/Task_04_Descriptive_Stats.](https://github.com/peram123/Task_04_Descriptive_Stats.)

[https://github.com/peram123/Task_05_Descriptive_Stats](https://github.com/peram123/Task_05_Descriptive_Stats)

[https://github.com/peram123/Task_06_Deep_Fake](https://github.com/peram123/Task_06_Deep_Fake)

---

## 📎 Appendices  

- **Prompts:** `llm_prompts.txt`.  
- **Raw Outputs:** Annotated ✅/❌ logs in `validation.ipynb`.  
- **Data Lineage:** XML scrape → CSV merge for Lacrosse; Facebook/Twitter for Election.  
- **Reproducibility:** Random seeds logged; outputs consistent across frameworks.  
- **Visualizations:** Histograms, boxplots, efficiency charts.  

---

## 👩‍💻 Author  
**Lakshmi Peram**  
 [peramlakshmi06@gmail.com](mailto:peramlakshmi06@gmail.com)  
M.S. Applied Data Science, Syracuse University  
