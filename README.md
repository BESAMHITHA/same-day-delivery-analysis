
# The Cost of Convenience: Is Same-Day Delivery Worth It?

**Tags:** SQL · Python · Tableau · Business Analytics  
**Role:** Data Analyst / Business Analyst  

---

## 1. Business Context
E-commerce players increasingly offer **same-day delivery** as a competitive differentiator.  
But speed comes at a cost — higher logistics spend, operational strain, and potential returns.  

**Business Question:**  
👉 *Is same-day delivery worth it compared to standard and two-day delivery?*  

**Stakeholders:**
- **Operations:** cost & efficiency of fulfillment
- **Customer Experience:** repeat orders & satisfaction
- **Strategy/Finance:** profitability tradeoffs & long-term loyalty

---

## 2. Data & KPIs
- **Source:** Synthetic transactional dataset (~10k orders)  
- **Fields:** order_id, order_date, delivery_type, product_category, region, revenue, delivery_cost, profit, returns, repeat_flag  
- **KPIs Analyzed:**
  - Average Profit per Order (`revenue – delivery_cost`)
  - Return Rate (% of orders returned)
  - Repeat Purchase Rate (% of customers ordering again)
  - Regional & Product Category Variations

---

## 3. Methodology
- **Prep & EDA:** Cleaned and explored data in Python (Pandas, Notebooks included)  
- **KPIs:** Calculated Profit, Return %, and Repeat % by delivery type, region, and category  
- **Visualization:** Built multiple Tableau dashboards for descriptive, diagnostic, and scenario analysis  
- **Business Lens:** Evaluated tradeoffs between cost, speed, and customer retention

---

## 4. Dashboards

### 📊 4.1 KPI Comparison (Baseline Executive View)
- Highlights Avg Profit, Return %, Repeat % by delivery type  
- Shows Standard Delivery as the most balanced option  

📸 *Screenshot Placeholder*  
![KPI Dashboard](assets/kpi_dashboard.png)

---

### 📊 4.2 Tradeoff Scatterplot
- X = Avg Profit per Order  
- Y = Repeat Rate  
- Size = Return Rate  
- Color = Delivery Type  
- Quadrants show Standard (balanced), Same-Day (high-risk, low-profit), Two-Day (middle ground)  

📸 *Screenshot Placeholder*  
![Tradeoff Scatterplot](assets/scatterplot_dashboard.png)

---

### 📊 4.3 What-If Scenario (Same-Day Premium)
- Parameter slider: add $0–$20 delivery premium  
- Adjusted Profit recalculates in real-time  
- Sensitivity line shows at what surcharge Same-Day approaches Standard  
- Insight: Even with +$10 premium, Same-Day still lags Standard due to high returns  

📸 *Screenshot Placeholder*  
![What-If Dashboard](assets/whatif_dashboard.png)

---

### 📊 4.4 Root Cause Analysis – Returns by Product Category
- Side-by-side bar chart: Return % by category & delivery type  
- Heatmap highlights risky categories (e.g., Clothing ~22% return rate for Same-Day)  
- Insight: Speed amplifies fit/quality issues in Clothing, while categories like Books/Beauty remain stable  

📸 *Screenshot Placeholder*  
![Returns Dashboard](assets/returns_dashboard.png)

---

## 5. Key Insights
- **Same-Day Delivery**
  - Highest return rate (~20%)  
  - Lowest profit (~$80/order)  
  - No repeat-purchase advantage  
- **Standard Delivery**
  - Highest profit (~$91/order)  
  - Lowest returns (~5.5%)  
  - Strong repeat rate → most balanced  
- **Two-Day Delivery**
  - Slightly less profit than Standard  
  - Better than Same-Day on returns & repeat  

---

## 6. Conclusion & Recommendation
⚖️ **Tradeoff Analysis:** Same-Day adds cost without measurable loyalty benefit.  
📈 **Strategic Recommendation:**  
- Keep **Standard Delivery** as the **core offering**.  
- Offer **Same-Day selectively** — e.g., premium customers, urgent SKUs, high-margin categories.  
- Explore **Two-Day** as an additional cost-conscious alternative.  

---

## 7. Artifacts
- 📊 [Tableau Dashboards](#) *(link to Tableau Public once published)*  
- 📓 [EDA Notebook](./Data%20Exploration%20(EDA).ipynb)  
- 📝 [Dataset Generation Code](./Python%20Code%20to%20Create%20the%20Dataset.ipynb)  
- 📂 [Datasets](./same_day_delivery_analysis.csv)  

---

## 8. Next Steps
- Add **Customer LTV & churn** to measure long-term impact  
- SKU-level profitability → identify categories where Same-Day could work  
- Simulate **delivery pricing models** (premium vs free shipping strategies)  

---
