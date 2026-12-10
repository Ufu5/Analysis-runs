# Customer insights analysis of a B2B fintech android app 

An exploratory text-mining and voice-of-customer (VoC) analysis of **6,592** mobile app reviews (`Google Play`, French market) targeting freelancers, independent contractors, and SMBs between **September 2017 and December 2026**.

This project quantifies shifts in user sentiment over time, isolates primary product + support friction points and attempts to determine the recurring escalation journey experienced by dissatisfied users.

---

## 📊 Dataset Overview

* **Total Reviews Analyzed:** 6,592
* **Target Segment:** Freelancers, Independents, and Small-to-Medium Businesses (SMBs)
* **Timeframe:** September 2017 – December 2026
* **Rating Distribution:**
  * **4–5 Stars (Positive):** 5,638 reviews (85.53%)
  * **3 Stars (Neutral):** 116 reviews (1.76%)
  * **1–2 Stars (Negative):** 838 reviews (12.71%)
* **Overall Mean Rating:** 4.41 / 5.00

> **Privacy Note:** To protect user privacy and comply with repository guidelines, raw review exports containing user identifiers, device metadata, and verbatim personal details are excluded from this repository.

---

## 📈 Sentiment Trend: The 2024–2026 Friction Surge

While historical sentiment remained overwhelmingly positive prior to 2024, negative review share (`1–2 stars`) quadrupled over a three-year span:

| Year | Negative Share (1–2 Stars) | Negative / Total Reviews |
| :--- | :---: | :---: |
| **2023** | 6.91% | 73 / 1,057 |
| **2024** | 14.04% | 147 / 1,047 |
| **2025** | 22.22% | 186 / 837 |
| **2026** | 26.77% | 212 / 792 |

Across **2025–2026 combined**, negative reviews accounted for **24.43%** (398 of 1,629) of all feedback.

---

## 🔍 Primary Friction Themes (1–2 Star Reviews)

Using multi-label keyword and regex pattern matching across the 838 negative reviews, seven core friction areas emerged (reviews may match multiple themes):

| Friction Theme | All-Time Negative (`n = 838`) | % Share | 2025–2026 Negative (`n = 398`) | % Share |
| :--- | :---: | :---: | :---: | :---: |
| **Transfers, Payments & Card Issues** | 257 | 30.67% | 121 | 30.40% |
| **Customer Support & Responsiveness** | 235 | 28.04% | 132 | 33.17% |
| **Pricing, Fees & Billing Issues** | 205 | 24.46% | 94 | 23.62% |
| **Login, Auth & Device Enrollment** | 179 | 21.36% | 92 | 23.12% |
| **Invoicing, Accounting & Exports** | 176 | 21.00% | 96 | 24.12% |
| **Account Opening, KYC & Compliance** | 169 | 20.17% | 76 | 19.10% |
| **App Bugs, Stability & Updates** | 87 | 10.38% | 46 | 11.56% |

### Key Takeaways
1. **Support Bottlenecks Overtook Payment Issues in 2025–2026:** Mentions of customer support climbed to **33.17%** of negative feedback in 2025–2026, driven by slow email turnaround times, AI chatbot loops, and phone lines redirecting back to email.
2. **High Stakes for B2B Money Movement:** Nearly a third (**30.67%**) of negative reviews cite blocked transfers, card declines, or sudden account freezes that directly disrupt business operations.
3. **Authentication & Device Lockouts:** Over one-fifth (**21.36%**) of complaints stem from lost access during phone changes, device disenrollment, or two-factor authentication failures.
4. **Workflow Regressions:** Increasing friction around invoicing, direct debit mandates, accounting exports (**24.12%** in 2025–2026), and post-update bugs (**11.56%**).

---

## 🗺️ Synthesized Escalation Journey (1-Star Pattern)

Qualitative synthesis of 1-star reviews reveals a recurring 8-stage failure loop when users encounter an account or payment block:

```text
[1. Loss of Access / Frozen Funds]
        │
        ▼
[2. In-App AI Chatbot Loop]
        │
        ▼
[3. Delayed Handoff to Human Agent]
        │
        ▼
[4. Context Loss (User Re-explains Issue)]
        │
        ▼
[5. Internal Silos / Team Ping-Pong (24h–48h cycles)]
        │
        ▼
[6. Public 1-Star Store Review]
        │
        ▼
[7. Generic / Copy-Paste "Send an Email" Reply]
        │
        ▼
[8. Account Closure & Churn to Competitor]
```

### Anonymized User Pain-Point Summaries
* **Context Loss Across Agents:** Users report waiting 24–48 hours per reply, only to have a new support agent join the thread without reading prior messages—forcing business owners to spend more time managing support tickets than running their business.
* **Omnichannel Dead-Ends:** When a device becomes disenrolled or an account is locked, users describe getting trapped in an in-app chatbot loop while phone support redirects them to an unmonitored or slow email queue.
* **Regulatory Catch-22s:** Newly onboarded or restricted users report circular compliance blocks (e.g., needing account details to obtain a regulatory document, while the account remains locked until that document is provided).

---

## 🛠️ Methodology & Limitations

* **Classification Approach:** Themes were extracted using French-language keyword/regex dictionaries covering payment operations, support channels, billing, authentication, B2B accounting tools, KYC/compliance, and app stability.
* **Non-Mutually Exclusive Counts:** Because a single review often describes cascading issues (e.g., an app bug blocking a transfer, followed by slow support), theme percentages sum to >100%.
* **Directional Estimates:** Keyword matching provides fast, reproducible volume estimates across large datasets, though subtle sarcasm or implicit complaints may require supervised LLM classification for finer precision.

---

## 🚀 Potential Next Steps

* [ ] Add zero-shot or fine-tuned transformer classification to compare against regex baseline counts.
* [ ] Correlate negative review spikes with specific app release versions and pricing/tier changes.
* [ ] Build an automated topic-modeling pipeline (e.g., BERTopic) to detect emerging friction themes in real time.
