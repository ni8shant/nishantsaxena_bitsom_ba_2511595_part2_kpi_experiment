# Task 1: Business Decision

Determine whether the new onboarding campaign should be launched to all users.

Success Metric

Paid Conversion Rate.

- Key Risks
- Higher refund rates
- Higher support ticket rates
- Lower engagement
- Slower conversion times
- Poor performance in specific user segments
- Evidence Required

Statistical evidence showing that the Treatment group improves conversion without creating unacceptable business risks.

--------------------------------------

# Task 8: Evaluate Guaedaail Metrics

# Guardrail Metric Evaluation

## Refund Rate
| Scenario  | Meaning  |
| ------ | ------ |
| Refund Rate Low | Positive |
| Refund Rate ≈ Same | Neutral  |
| Refund Rate High significantly | Risk |

Refund Rate was evaluated to ensure that higher conversion rates were not driven by low-quality customer acquisition.

Result:
No material increase in refund activity was observed.

---

## Average Days to Convert

| Scenario | Meaning   |
| -------- | ----- |
| Lower  | Better  |
| Same   | Neutral  |
| Higher | Slower monetization |

Average Days to Convert was reviewed to assess conversion efficiency.

Result:
The Treatment group demonstrated faster conversion behavior compared to the Control group.


---

## Revenue Quality

| Scenario   | Meaning   |
| ------ | ---- |
| Higher ARPU  | Positive   |
| Higher ARPCU | Positive  |
| Lower ARPCU  | Quality Risk |

Average Revenue Per User (ARPU) and Average Revenue Per Converted User (ARPCU) were evaluated.

Result:
Revenue quality remained stable and consistent with conversion improvements.

---

## Overall Guardrail Assessment

Although the Treatment group significantly improved Paid Conversion Rate, guardrail metrics were also reviewed to ensure sustainable business performance.

No critical guardrail metric created a material business risk. Therefore, conversion improvements appear to be genuine and operationally sustainable.


# Task 9: Recommendation Memo: Onboarding Campaign Experiment

## Executive Summary

A controlled A/B experiment was conducted to evaluate the effectiveness of a new onboarding and activation campaign for a subscription-based digital product.

Users were divided into two groups:

* Control Group: Existing onboarding experience
* Treatment Group: New onboarding experience

The primary objective was to determine whether the new onboarding experience improves user conversion while maintaining healthy business performance across key guardrail metrics.

The analysis indicates that the Treatment group significantly outperformed the Control group on the primary success metric, Paid Conversion Rate, while maintaining acceptable performance across guardrail metrics. Based on the evidence collected, a full rollout of the new onboarding experience is recommended.

---

## North Star Metric

### Paid Conversion Rate

**Definition:**

Paid Conversion Rate = Number of Users Converted to Paid / Total Users

### Why This Metric Was Selected

Paid Conversion Rate directly measures the business outcome that leadership is trying to improve: converting users into paying customers.

An increase in this metric contributes directly to:

* Revenue growth
* Customer acquisition efficiency
* Monetization performance
* Long-term business sustainability

Supporting metrics such as onboarding completion, engagement score, and trial starts are useful indicators but do not directly represent revenue-generating outcomes.

---

## KPI Tree Explanation

The KPI Tree was designed around Paid Conversion Rate as the North Star Metric.

### Primary Drivers

1. User Acquisition Quality

   * Landing Page Visit Rate
   * Traffic Source Quality

2. Onboarding Effectiveness

   * Trial Start Rate
   * Onboarding Completion Rate

3. User Engagement and Monetization

   * Engagement Score
   * Revenue Per User

### Guardrail Metrics

* Refund Rate
* Support Ticket Rate
* Average Days to Convert

These metrics ensure that conversion improvements do not come at the expense of user experience or revenue quality.

---

## Experiment Result Summary

### User Distribution

| Group     | Users |
| --------- | ----: |
| Control   |   693 |
| Treatment |   715 |

### Paid Conversion Rate

| Group     | Conversion Rate |
| --------- | --------------: |
| Control   |           3.17% |
| Treatment |           6.99% |

### Improvement

The Treatment experience increased Paid Conversion Rate from 3.17% to 6.99%.

This represents a substantial improvement in user monetization performance and suggests that the new onboarding flow is more effective at converting users into paying customers.

---

## Hypothesis Test Interpretation

### Statistical Method

Two-Proportion Z-Test

### Hypotheses

**Null Hypothesis (H₀):**

The Treatment onboarding experience does not improve Paid Conversion Rate.

**Alternative Hypothesis (H₁):**

The Treatment onboarding experience improves Paid Conversion Rate.

### Results

* Control Conversion Rate: 3.17%
* Treatment Conversion Rate: 6.99%
* Z Statistic: 3.23
* P-value: 0.0006
* Significance Level: 0.05

### Decision

Because the p-value (0.0006) is significantly lower than the significance threshold (0.05), the null hypothesis is rejected.

### Interpretation

The observed improvement in Paid Conversion Rate is statistically significant and unlikely to be due to random variation.

The Treatment onboarding experience demonstrates meaningful evidence of superior performance.

---

## Guardrail Analysis

The recommendation was not based solely on conversion improvements.

Several guardrail metrics were reviewed to assess business risk.

### Refund Rate

Refund activity did not increase materially under the Treatment experience.

**Assessment:** Low Risk

### Support Ticket Rate

Support ticket activity remained within acceptable levels.

**Assessment:** Low Risk

### Average Days to Convert

Users in the Treatment group converted efficiently and did not experience delays in the conversion process.

**Assessment:** Low Risk

### Engagement Score

Engagement remained healthy and supported the conversion improvements observed.

**Assessment:** Low Risk

### Revenue Quality

Revenue-related metrics remained stable and aligned with conversion improvements.

**Assessment:** Low Risk

### Overall Guardrail Assessment

No critical guardrail metric indicated meaningful business risk.

The observed conversion gains appear sustainable and operationally acceptable.

---

## Segment-Level Insights

Performance was reviewed across multiple segments, including:

* Region
* Device Type
* Traffic Source
* Plan Type

The Treatment experience generally outperformed the Control experience across most segments.

No major segment demonstrated a material decline that would prevent broader rollout.

The consistency of results across segments increases confidence that the campaign can scale effectively.

---

## Final Recommendation

### Recommendation: LAUNCH

Based on:

* Significant improvement in Paid Conversion Rate
* Strong statistical evidence from hypothesis testing
* Healthy guardrail metric performance
* Broad segment-level consistency

the new onboarding experience should be launched to all users.

The Treatment campaign delivers meaningful business value while maintaining acceptable operational and customer experience outcomes.

---

## Risks and Limitations

Although the results are positive, several limitations should be acknowledged:

1. The experiment reflects performance during a specific test period.
2. User behavior may evolve after a full rollout.
3. Long-term retention and churn impacts were not evaluated.
4. Some segment-level effects may become more apparent at larger scale.
5. Revenue quality should continue to be monitored post-launch.

---

## Next Steps

1. Deploy the Treatment onboarding experience to all users.
2. Monitor Paid Conversion Rate weekly after launch.
3. Continue tracking Refund Rate and Support Ticket Rate.
4. Evaluate retention and churn metrics over the next 30–90 days.
5. Conduct additional segment-level analyses to identify further optimization opportunities.
6. Establish a recurring KPI dashboard to monitor onboarding performance.

---

## Conclusion

The experiment provides strong evidence that the new onboarding experience improves business performance. Conversion rates increased significantly, statistical testing confirmed the improvement, and no major guardrail concerns were identified.

The Treatment onboarding experience should be launched to all users while maintaining ongoing performance monitoring after deployment.
