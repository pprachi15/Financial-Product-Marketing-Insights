
# Financial Product Marketing Insights Dashboard  
A Tableau dashboard analyzing customer response behavior, campaign efficiency, and marketing performance for financial products.
## [Click to View Dashboard](https://public.tableau.com/views/FinancialProductMarketingInsights/FinancialProductMarketingInsights?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


<img width="1511" height="919" alt="image" src="https://github.com/user-attachments/assets/024b4754-9f0b-4a7a-b5b7-3265362118e7" />


## Overview  
This project explores how customers respond to marketing campaigns for deposit products. Using the Bank Marketing dataset, I built a Tableau dashboard that visualizes conversion patterns, channel performance, campaign timing, customer value indicators, and behavioral predictors. The goal is to help financial institutions improve marketing efficiency, targeting accuracy, and campaign strategy.

---

## Business Problem  
Financial institutions invest heavily in marketing outreach to promote deposit and savings products. However, campaign performance varies widely across channels, customer profiles, and timing. Without clarity on which segments convert, which channels are efficient, and how contact frequency affects outcomes, institutions risk overspending, under targeting, and reducing engagement.

This dashboard provides a structured view of marketing performance to guide more efficient and customer aligned decision making.

---

## Dataset  
The dataset includes customer attributes and campaign interactions from a real bank marketing program:

- demographic variables (age, job, education, marital status)  
- financial profile indicators (balance, housing, loan status)  
- campaign behavior (contact method, duration, number of contacts, previous interactions)  
- final outcome (deposit = yes or no)

The target variable is **deposit**, converted to a numeric field (1 for yes, 0 for no).

---

## Dashboard Components  
The dashboard is organized into three panels:

### **Panel 1 — Campaign Reality Check**
- Conversion by Job  
- Channel Performance Breakdown  
- When Do People Say Yes (day vs month heatmap)  
- Top KPIs: Conversion Rate, Responder Balance, Contact Efficiency, Previous Response and Uplift  

### **Panel 2 — Effort vs Outcome**
- Contact Frequency vs Response Curve  
- Conversion by Contact Method with cost simulation  

### **Panel 3 — Customer Value Lens**
- Balance Distribution for Responders vs Non Responders  
- Education Segments That Convert  
- Behavioral Predictors (balance, duration, previous, campaign)

---

## Key Insights
- Management, retired, and tertiary educated groups convert strongest, showing more interest in deposit products.  
- Direct channels such as cellular and telephone convert at higher rates than unknown outreach methods.  
- May and June exhibit the strongest response activity, indicating clear seasonal timing patterns.  
- Conversion drops sharply after 3 contacts, confirming that over contacting reduces engagement.  
- Higher balance customers show stronger interest in deposit products, reflecting a wealth driven response pattern.  
- Tertiary education shows the highest conversion, indicating that financial literacy impacts campaign performance.  
- Longer call duration correlates with stronger response behavior, signaling deeper engagement during outreach.

---

## Product Manager Perspective  
From a product lens, this analysis guides decisions across targeting, timing, contact strategy, and channel allocation.  
PM actions informed by these insights include:

- focus acquisition efforts on segments with higher conversion lift  
- shift spend toward channels that produce higher response quality  
- limit contact frequency to avoid engagement decline  
- align outreach timing with natural customer behavior cycles  
- incorporate behavioral indicators like call duration into targeting rules  

By pairing analytics with product strategy, institutions can increase marketing ROI, strengthen customer trust, and improve overall acquisition quality.

---

## Tools Used  
- Tableau  
- Excel  
- Bank Marketing Dataset (Kaggle)  

---

## Future Enhancements  
- add cost data to calculate CPA and ROMI  
- build predictive models to score contact readiness  
- simulate channel reallocation scenarios  
- add cohort views by campaign month  
- integrate Python made scatter matrix and advanced segment analysis

---

## About  
This project is part of my Applied Business Strategy Challenge where I solve real fintech problems through analytics and product thinking.

If my work aligns with the needs of your team I would welcome a conversation.✨

