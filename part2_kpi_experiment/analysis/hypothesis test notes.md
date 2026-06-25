# Task 6: Frame Hypotheses

## Metric Being Tested

**Paid Conversion Rate**

Formula:

Paid Conversion Rate = Number of Users Converted to Paid / Total Users

Control Group Conversion Rate = 3.17%

Treatment Group Conversion Rate = 6.99%

---

## Why This Metric Was Chosen

Paid Conversion Rate was selected as the primary metric because it is the North Star Metric for this experiment.

The objective of the onboarding campaign is to increase the number of users who become paying customers. A higher conversion rate directly contributes to revenue growth, customer acquisition efficiency, and overall business performance.

While metrics such as Landing Page Visit Rate, Trial Start Rate, Onboarding Completion Rate, and Engagement Score provide useful insights into user behavior, they are supporting metrics. Paid Conversion Rate represents the final business outcome that leadership wants to improve.

---

## Null Hypothesis (H₀)

The new onboarding campaign does not improve the Paid Conversion Rate.

Mathematically:

H₀: Treatment Conversion Rate ≤ Control Conversion Rate

---

## Alternative Hypothesis (H₁)

The new onboarding campaign improves the Paid Conversion Rate.

Mathematically:

H₁: Treatment Conversion Rate > Control Conversion Rate

---

## Type of Test

**One-Tailed Test**

Reason:

The business objective is specifically to determine whether the Treatment experience produces a higher conversion rate than the existing onboarding experience.

The experiment is not testing for any difference in either direction; it is testing for improvement.

---

## Significance Level

α = 0.05 (5%)

Decision Rule:

* If p-value < 0.05, reject the null hypothesis.
* If p-value ≥ 0.05, fail to reject the null hypothesis.

---

## Test Method

Two-Proportion Z-Test

Reason:

* There are two independent groups (Control and Treatment).
* The outcome variable (Converted to Paid) is binary (0 or 1).
* The objective is to compare conversion rates between the two groups.

Therefore, a Two-Proportion Z-Test is an appropriate statistical method.

---

## Interpretation Logic

If the statistical test shows a p-value below the significance threshold of 0.05, we conclude that the Treatment group achieved a statistically significant improvement in Paid Conversion Rate.

In that case, the new onboarding campaign demonstrates evidence of better performance and may be considered for rollout, subject to guardrail metric evaluation.

If the p-value is greater than or equal to 0.05, there is insufficient evidence to conclude that the Treatment campaign improves conversion performance, and a full rollout would not be recommended based on conversion results alone.

---

## Connection to Business Decision

The purpose of this hypothesis test is to provide statistical evidence for the launch decision.

A significant increase in Paid Conversion Rate would indicate that the Treatment onboarding experience is more effective at converting users into paying customers.

However, the final recommendation will also consider guardrail metrics such as:

* Refund Rate
* Support Ticket Rate
* Engagement Score
* Days to Convert

to ensure that conversion gains are not achieved at the expense of user experience or revenue quality.

------------------------------------

# Task 7: Perform Hypothesis or A/B Test Analysis


## Hypothesis Test Results

### Test Inputs

Control Group Users = 693

Treatment Group Users = 715

Control Group Conversions = 22

Treatment Group Conversions = 50

Control Conversion Rate = 3.17%

Treatment Conversion Rate = 6.99%

### Statistical Test

Two-Proportion Z-Test

### Results

Z Statistic = 3.23

P-value = 0.00053

Significance Level = 0.05

### Decision

Since the p-value (0.00053) is less than the significance level (0.05), the null hypothesis is rejected.

### Business Interpretation

The Treatment onboarding experience generated a statistically significant improvement in Paid Conversion Rate compared to the Control experience.

The observed conversion rate increased from 3.17% to 6.99%, representing a meaningful improvement in user monetization.

Based on conversion performance alone, the Treatment experience demonstrates strong evidence of effectiveness and should be considered for rollout, subject to guardrail metric evaluation.
