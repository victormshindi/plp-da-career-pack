# Interview Preparation

**Candidate:** Victor Mshindi  
**Target role:** Junior Data Analyst  
**Focus project:** Mobile Money Transaction Risk & Monitoring — PaySim Analytics Study

## Technical questions and sample answers

### 1. Walk me through your PaySim capstone project. What problem were you solving, and what was your biggest finding?

**Sample answer:**

My capstone analysed the PaySim synthetic mobile-money transaction dataset to understand patterns in transactions labelled as fraudulent and identify areas that could help prioritise transaction monitoring. I used Python with pandas for data preparation and analysis, SQL/SQLite for querying, statistical methods for comparing transaction amounts, and Looker Studio for presenting findings.

The dataset contained about 6.36 million transactions and 8,213 fraud-labelled records. One important finding was that the existing `isFlaggedFraud` field captured only 16 of those 8,213 labelled cases. That is approximately 0.19% recall. This showed that the existing flag alone was insufficient for identifying most fraud-labelled activity in this dataset. Because PaySim is synthetic, the results should be treated as analytical findings from a simulation, not proof of performance in a live financial institution.

### 2. Why would you examine both the mean and the median transaction amount?

**Sample answer:**

The mean gives the arithmetic average, but it can be strongly affected by unusually large transactions. The median is the middle value and is more resistant to extreme values. Looking at both helps me understand whether the distribution is skewed and whether a few very large transactions are pulling the average upward. For transaction data, I would also inspect the distribution and relevant percentiles before drawing conclusions.

### 3. Transaction volume drops by 18% on a Tuesday morning compared with the previous four Tuesdays. How would you investigate?

**Sample answer:**

First, I would confirm that the drop is real by checking data freshness, missing records, pipeline failures and whether the comparison uses the same time window. Then I would break the change down by transaction type, channel, region, customer segment and service status to locate where the decline occurred. I would compare the result with normal variation and check for incidents such as network outages, service disruptions or operational changes. I would communicate the evidence, likely explanations and any remaining uncertainty before recommending action.

### 4. How would you handle missing values and duplicate records in a transaction dataset?

**Sample answer:**

I would first measure how many values are missing and duplicated, and inspect which columns are affected. I would not automatically delete records. I would check whether duplicates are exact duplicates or legitimate repeated transactions, and investigate why values are missing. Depending on the field and business meaning, I might correct, retain, exclude or impute values, documenting each decision. I would then validate row counts and key business rules after cleaning.

### 5. What is the difference between correlation and causation?

**Sample answer:**

Correlation describes an association between two variables: when one changes, the other tends to change in some way. Causation means a change in one variable produces a change in another. Correlation alone does not prove causation because other factors may influence both variables, or the relationship may be coincidental. I would avoid making causal claims from descriptive analysis alone and would need an appropriate study design or further evidence to support them.

## Behavioural questions — STAR practice

Use these as speaking guides. Keep the details accurate to your own experience and adjust any wording that does not reflect what you personally did.

### 1. Tell me about a time you worked through a challenging technical problem.

**Situation:** While developing my PLP PaySim capstone, I encountered notebook and code-organisation issues that interrupted my analysis workflow.

**Task:** I needed to recover the correct notebook structure, make sure the analysis cells were in the right format, and get the project into a state where it could be executed and shared.

**Action:** I checked the notebook structure, identified misplaced content and syntax problems, corrected the affected cells, and reran the notebooks to verify that they executed successfully. I also checked the Git status and repository contents before publishing the final project.

**Result:** I completed and published the capstone with three working notebooks, supporting reports and project documentation. The experience reinforced the importance of debugging systematically and validating work before submission.

### 2. Tell me about a time you communicated analytical findings.

**Situation:** My PaySim capstone involved a large synthetic transaction dataset, and the results needed to be understandable beyond the code and notebooks.

**Task:** I needed to present the key findings in a way that could help a stakeholder understand transaction-monitoring patterns.

**Action:** I summarised the main metrics, compared fraud-labelled activity across transaction categories, evaluated the existing flag and prepared stakeholder-facing reports and a Looker Studio dashboard.

**Result:** I produced a dashboard and written outputs that made the findings easier to review. I also recognised that I need to improve how concisely I explain the most important points verbally, which is an area I am actively practising.

## Final interview reminders

- Answer the question directly before adding detail.
- Use a clear structure: **Point → Explanation → Example → Conclusion**.
- For project questions, cover **Problem → Data → Tools → Method → Finding → Limitation**.
- Explain technical terms in plain language.
- State when data is synthetic and distinguish fraud-labelled records from confirmed real-world fraud.
- Do not claim that an analysis was deployed in a live production environment.
