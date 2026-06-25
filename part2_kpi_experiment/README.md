# Task 1: Business Problem

The company has introduced a new onboarding and activation campaign for new users of its subscription-based digital product. Users were randomly assigned to either the existing onboarding experience (Control group) or the new onboarding experience (Treatment group).

Leadership must decide whether the new onboarding campaign should be launched to all users.

The primary objective is to improve user conversion from signup to paid subscription while maintaining a positive user experience and revenue quality.

This decision impacts multiple stakeholders, including:

Product Management Team
Growth and Marketing Team
Revenue Team
Customer Success Team
New Users

The key success metric is the Paid Conversion Rate, which measures the percentage of users who become paying customers.

However, conversion improvement alone is not sufficient. The analysis must also monitor important business risks, including:

Increased refund requests
Increased customer support burden
Lower user engagement
Longer conversion time
Segment-level performance deterioration

Before recommending a full rollout, statistical evidence must demonstrate that the Treatment group performs significantly better than the Control group on the primary success metric while maintaining acceptable guardrail metrics.

### Task 2: Define the North Star Metric

## Selected North Star Metric
# Paid Conversion Rate

- Definition:
Paid Conversion Rate = Number of users converted to paid subscription ÷ Total users

## Why Paid Conversion Rate is the Main Success Metric

The objective of the new onboarding campaign is to improve user activation and ultimately increase the number of paying customers.

A subscription business generates revenue only when users convert from free or trial users to paid subscribers. Therefore, the most direct measure of whether the campaign is successful is the Paid Conversion Rate.

If the Treatment group produces a higher Paid Conversion Rate than the Control group, it indicates that the new onboarding experience is more effective at guiding users through the customer journey and generating business value.

## Why Other Metrics Are Supporting Metrics Instead of the North Star

Several metrics in the dataset help explain user behavior, but they are intermediate or supporting metrics.

| Supporting Metric | Why It Is Not the North Star|
|-|-|
| Landing Page Visit Rate | Measures awareness and traffic quality, but does not generate revenue directly.|
| Trial Start Rate | Indicates initial interest but does not guarantee payment. |
| Onboarding Completion Rate | Measures activation success but not monetization.|
| Average Engagement Score | Shows product usage and interest but does not directly translate into revenue.|
| Average Revenue per User (ARPU) | Influenced by pricing and plan mix, not solely onboarding effectiveness.|
|Average Days to Convert | Measures speed of conversion rather than conversion success.|

These metrics help explain why conversion changes, but the final business outcome is whether users become paying customers.

## How Paid Conversion Rate Connects to Business Growth

Paid Conversion Rate directly influences business growth because:

1. More paying customers increase recurring subscription revenue.
2. Higher conversion improves return on marketing and acquisition spending.
3. Better conversion increases customer lifetime value potential.
4. Revenue growth can occur without increasing acquisition costs.
5. Improvements in conversion scale across the entire user base when the campaign is rolled out.

For a subscription business, increasing the percentage of users who become paying customers is one of the most efficient ways to drive sustainable growth.

## What Could Go Wrong if This Metric Is Optimized Blindly

Although Paid Conversion Rate is the North Star metric, focusing on it alone can create unintended consequences.

Potential risks include:

- Increased Refund Requests

Users may convert initially but later request refunds if expectations are not met.

- Higher Support Ticket Volume

Aggressive onboarding tactics may confuse users and increase customer support workload.

- Lower User Engagement Quality

Users might convert quickly but fail to become active long-term users.

- Poor Revenue Quality

Conversion may increase while average revenue per user decreases.

- Segment-Level Problems

The Treatment experience may work well overall but perform poorly for specific segments such as certain regions, device types, or traffic sources.

For these reasons, guardrail metrics such as Refund Rate, Support Ticket Rate, Engagement Score, and Days to Convert must also be evaluated before making a rollout recommendation.


### Task 4: Clean and Prepare Experiment Data

The dataset was reviewed for quality and suitability before experiment analysis.

## Missing Values

The following missing values were identified:

* Device Type: 18 records
* Traffic Source: 24 records
* Engagement Score: 14 records
* Days to Convert: 1336 records

Missing Days to Convert values were expected because only converted users have a conversion date. These records were retained.

## Group Counts

The experiment groups were balanced:

* Control Group: 693 users
* Treatment Group: 715 users

## Duplicate User IDs

No duplicate user IDs were identified.

## Binary Field Validation

All binary fields were validated to ensure values were limited to 0 and 1. No invalid binary values were detected.

## Revenue Outlier Review

Revenue was reviewed using the IQR method. Potential outliers were retained because they may represent legitimate high-value customers.

## Segment Distribution Review

Region, Device Type, Traffic Source, and Plan Type distributions were compared across Control and Treatment groups. No material imbalance was observed.

-------------------------

# README Requirements - KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign to improve user conversion and early engagement.

To evaluate the effectiveness of the new experience, users were randomly assigned to one of two groups:

* Control Group: Existing onboarding experience
* Treatment Group: New onboarding experience

The objective of this experiment was to determine whether the Treatment onboarding experience should be rolled out to all users.

The analysis focused on measuring conversion improvements while ensuring that key business guardrail metrics remained healthy.

---

## Dataset Description

Dataset File:

`data/campaign_experiment_data.xlsx`

The dataset contains user-level experiment data for both Control and Treatment groups.

Key fields include:

* User ID
* Experiment Group
* Region
* Device Type
* Traffic Source
* Plan Type
* Landing Page Visited
* Trial Started
* Onboarding Completed
* Converted to Paid
* Revenue
* Refund Requested
* Support Ticket Raised
* Engagement Score
* Days to Convert

The dataset was used to evaluate onboarding performance, conversion outcomes, user engagement, and business impact.

---

## North Star Metric Selected

### Paid Conversion Rate

Formula:

Paid Conversion Rate = Converted Users ÷ Total Users

### Why This Metric Was Selected

Paid Conversion Rate directly measures the company's ability to convert users into paying customers.

This metric was selected as the North Star Metric because:

* It directly impacts revenue growth.
* It measures the effectiveness of the onboarding experience.
* It aligns with the business objective of increasing monetized users.
* It provides a clear basis for the rollout decision.

Supporting metrics such as onboarding completion, engagement score, and trial starts help explain user behavior but do not directly represent business monetization.

---

## KPI Tree Summary

The KPI Tree was built around Paid Conversion Rate.

### North Star Metric

* Paid Conversion Rate

### Primary Drivers

#### 1. User Acquisition Quality

* Landing Page Visit Rate
* Traffic Source Quality

#### 2. Onboarding Effectiveness

* Trial Start Rate
* Onboarding Completion Rate

#### 3. User Engagement and Monetization

* Engagement Score
* Average Revenue Per User

### Guardrail Metrics

* Refund Rate
* Support Ticket Rate
* Average Days to Convert

The KPI Tree illustrates how user acquisition, onboarding performance, and engagement contribute to conversion outcomes while guardrail metrics protect against unintended negative consequences.

---

## Experiment Analysis Approach

The experiment data was reviewed and prepared before analysis.

### Data Quality Checks Performed

* Missing value review
* Group count validation
* Duplicate User ID check
* Binary field validation
* Revenue outlier review
* Segment distribution comparison

### Experiment Summary Metrics Calculated

* User Count
* Landing Page Visit Rate
* Trial Start Rate
* Onboarding Completion Rate
* Paid Conversion Rate
* Average Revenue Per User (ARPU)
* Average Revenue Per Converted User (ARPCU)
* Refund Rate
* Support Ticket Rate
* Average Engagement Score
* Average Days to Convert

### Segment-Level Analysis

Additional analysis was performed across:

* Region
* Device Type
* Traffic Source
* Plan Type

to identify segment-specific performance differences.

---

## Hypothesis Test Summary

### Business Question

Does the Treatment onboarding experience improve Paid Conversion Rate compared to the existing onboarding experience?

### Hypotheses

#### Null Hypothesis (H₀)

The Treatment onboarding experience does not improve Paid Conversion Rate.

#### Alternative Hypothesis (H₁)

The Treatment onboarding experience improves Paid Conversion Rate.

### Test Method

Two-Proportion Z-Test

### Significance Level

α = 0.05

### Results

* Control Conversion Rate: 3.17%
* Treatment Conversion Rate: 6.99%
* Z Statistic: 3.23
* P-value: 0.0006

### Decision

The p-value is lower than the significance threshold of 0.05.

Therefore, the null hypothesis is rejected.

### Interpretation

The Treatment onboarding experience produced a statistically significant improvement in Paid Conversion Rate.

---

## Guardrail Metrics Considered

To ensure sustainable business performance, the recommendation was not based solely on conversion improvements.

The following guardrail metrics were evaluated:

### Refund Rate

Reviewed to ensure conversion growth was not driven by low-quality customers.

### Support Ticket Rate

Reviewed to assess whether the new onboarding experience increased customer confusion or operational burden.

### Average Days to Convert

Reviewed to measure conversion efficiency.

### Engagement Score

Reviewed to assess user engagement quality.

### Revenue Quality

Reviewed through ARPU and ARPCU metrics.

### Segment-Level Review

Region, Device Type, Traffic Source, and Plan Type analyses were performed to identify potential performance declines.

Overall, no material business risk was identified from guardrail metrics.

---

## Final Recommendation

### Recommendation: LAUNCH

The Treatment onboarding experience should be launched to all users.

This recommendation is supported by:

* Significant improvement in Paid Conversion Rate
* Strong statistical evidence
* Positive user engagement indicators
* Stable revenue quality
* Acceptable guardrail metric performance
* Consistent segment-level results

The Treatment experience demonstrates clear business value and supports the company's growth objectives.

---

## Assumptions and Limitations

### Assumptions

* Users were randomly assigned to Control and Treatment groups.
* Experiment tracking data is accurate and complete.
* Conversion events were recorded consistently across groups.
* Revenue values accurately represent customer purchases.

### Limitations

* Results represent performance during the experiment period only.
* Long-term retention and churn impacts were not evaluated.
* Future user behavior may differ after a full rollout.
* Segment-level effects may change with larger sample sizes.
* Additional post-launch monitoring is recommended.

---

## Screenshots Included

### summary_metrics.png

Control vs Treatment experiment summary table.

### hypothesis_test_output.png

Hypothesis testing calculations, statistical output, p-value, and decision evidence.

### kpi_tree_preview.png

KPI Tree visualization showing the North Star Metric, KPI drivers, sub-drivers, and guardrail metrics.

---

## Repository Structure

part2_kpi_experiment/

├── data/
│   └── campaign_experiment_data.xlsx

├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md

├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md

├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png

└── README.md

---

## Conclusion

The analysis provides strong evidence that the new onboarding campaign improves user monetization performance. The Treatment experience nearly doubled the Paid Conversion Rate while maintaining acceptable performance across guardrail metrics.

Based on the experiment results, a full rollout of the Treatment onboarding experience is recommended.
