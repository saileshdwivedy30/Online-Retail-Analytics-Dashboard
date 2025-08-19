## 🎤 Portfolio Demo Script

**Start (30s)**
“Let me walk you through the analytics pipeline I built. Starting from raw ecommerce orders, I used Databricks to build a Medallion architecture: Bronze for raw, Silver for clean customer-attributable activity, and Gold for business-ready cohort and retention models. Then I surfaced insights in Tableau. I’ll show you two dashboards.”

---

**Dashboard 1 – Business Performance (40s)**
“This first dashboard gives an executive snapshot of business health.

* On the left you can see **revenue and active customers trend** — they move almost in lockstep, showing that growth is driven by customer acquisition.
* On the right, the **transactions trend** confirms that more orders directly fuel revenue spikes, especially at the end of 2011.
* The line chart below shows **average revenue per customer**. You’ll notice a dip early in the year but a strong rebound during the holiday season, meaning customers are spending more per order later on.
* Finally, the **crosstab** validates those insights with exact figures.”

---

**Dashboard 2 – Customer Retention & Behavior (40s)**
“Now let’s look at customer retention and behavior.

* The **cohort heatmap** shows how fast customers churn. Retention drops to \~20% by month 1, but then stabilizes for a small loyal base.
* The **overall retention curve** highlights this survival pattern: big early drop, then steady persistence.
* The **customer mix trend** tells us most activity later in the year comes from returning customers — people who left and came back.
* And the **revenue mix trend** shows those same returning customers are also the main revenue drivers, while continuously retained customers remain a very small share.

So, overall, the business is good at acquiring and reactivating customers, but weak at keeping them continuously loyal.”

---

**Close (10s)**
“This pipeline not only creates a clean single source of truth, but also provides actionable insights — like focusing on first-month retention improvements to drive long-term revenue. That’s the kind of end-to-end value I aim to bring as a data/analytics engineer.”