# What are we not seeing?

# Cryptographic inventory

Before starting the migration, we need to understand the problem. The first step is to build a cryptographic inventory.
Several free tools are currently available. However, each has its own characteristics. Some focus on network environments, others on applications, and others on certificates. That said, there is no point in running all these tools without first understanding what each one does and which environment it should be used in. Otherwise, the quality of the migration and your company's security could be compromised.

False positives and false negatives can also create financial and operational costs. That is why I decided to illustrate one of the problems in this initial phase mathematically.

In this example, all data is simulated: three classical algorithms (RSA, ECDSA and ECDH), three tools, and 3,000 files from 30 projects, split by project into a selection sample (2,000 files) and a test sample (1,000 files).

If we compare only each tool's total number of alerts with the total number of occurrences in the reference dataset, we may miss precisely the information that would help us choose which tool to use.


## Venn diagrams for the full dataset

Take a look at the **reference set**. We would rarely have a complete reference set in a real environment. Here, it lets us see what would otherwise remain invisible to us.

![Venn diagram of the reference set][fig-1]

These are the alerts from **tool A**. Visually, it seems to have gone beyond the scope, which may indicate a high number of false positives.

![Venn diagram of tool A's alerts][fig-2]

The alerts from **tool B** seem closer to what we see in the reference diagram.

![Venn diagram of tool B's alerts][fig-3]

And these are the alerts from **tool C**, which apparently made fewer detections.

![Venn diagram of tool C's alerts][fig-4]

## But is simply grouping the alerts enough to select the tools?

**The answer is no.** When we compare the alerts with the reference dataset, we can have true positives (TP), true negatives (TN), false positives (FP), and false negatives (FN). Each of these outcomes can carry a cost.

During a real benchmarking exercise I carried out with CBOMkit, cdxgen, and other libraries, I found several false negatives.

### Confusion matrices for the selection sample

![Confusion matrix for tool A][fig-5]

![Confusion matrix for tool B][fig-6]

![Confusion matrix for tool C][fig-7]

### Overall results by tool

| Tool | TP | TN | FP | FN |
| :--- | ---: | ---: | ---: | ---: |
| A | **302** | 5,422 | 149 | 127 |
| B | 290 | 5,466 | 105 | 139 |
| C | 268 | 5,557 | 14 | 161 |

Based on the overall confusion matrix, if coverage were the criterion, we would choose tool A. But is it best to limit our scope to a single tool?

### What if we analyze each algorithm separately?

| Algorithm | Tool | TP | TN | FP | FN |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **RSA** | A | **157** | 1,750 | 52 | 41 |
| **RSA** | B | 123 | 1,765 | 37 | 75 |
| **RSA** | C | 118 | 1,799 | 3 | 80 |
| **ECDSA** | A | 95 | 1,817 | 45 | 43 |
| **ECDSA** | B | **100** | 1,832 | 30 | 38 |
| **ECDSA** | C | 73 | 1,856 | 6 | 65 |
| **ECDH** | A | 50 | 1,855 | 52 | 43 |
| **ECDH** | B | 67 | 1,869 | 38 | 26 |
| **ECDH** | C | **77** | 1,902 | 5 | 16 |

For RSA, tool A detected the most occurrences. For ECDSA, it was tool B, and for ECDH, tool C.

## What if we combined the alerts from all three tools?

If we chose tool A for RSA, tool B for ECDSA, and tool C for ECDH, we would have 32 more detections than with tool A alone, a gain of approximately 10.59%.
The ECDSA difference between A and B (100 vs 95) is small enough to be noise: in the test sample, they tie.

But looking only at this gain ends up masking part of the result. Why?

In practice, tool A detects assets that B and C miss. The same applies to B and C. We would therefore achieve even greater coverage if we combined the alerts from all three tools across all files.

Look at what happens with each algorithm.

### Alerts and results by algorithm

| Algorithm | Union | Alerts | TP | TN | FP | FN |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| **RSA** | A ∪ B | 260 | 175 | 1,717 | 85 | 23 |
| **RSA** | A ∪ C | 240 | 186 | 1,748 | 54 | 12 |
| **RSA** | B ∪ C | 205 | 166 | 1,763 | 39 | 32 |
| **RSA** | A ∪ B ∪ C | 278 | **192** | 1,716 | 86 | 6 |
| **ECDSA** | A ∪ B | 197 | 125 | 1,790 | 72 | 13 |
| **ECDSA** | A ∪ C | 163 | 113 | 1,812 | 50 | 25 |
| **ECDSA** | B ∪ C | 154 | 119 | 1,827 | 35 | 19 |
| **ECDSA** | A ∪ B ∪ C | 208 | **132** | 1,786 | 76 | 6 |
| **ECDH** | A ∪ B | 163 | 79 | 1,823 | 84 | 14 |
| **ECDH** | A ∪ C | 141 | 84 | 1,850 | 57 | 9 |
| **ECDH** | B ∪ C | 133 | 90 | 1,864 | 43 | 3 |
| **ECDH** | A ∪ B ∪ C | 181 | **92** | 1,818 | 89 | 1 |

### Metrics by algorithm (%)

| Algorithm | Union | Precision | Recall | Accuracy | F1 | FPR | FNR |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **RSA** | A ∪ B | 67.31 | 88.38 | 94.60 | 76.42 | 4.72 | 11.62 |
| **RSA** | A ∪ C | 77.50 | 93.94 | 96.70 | 84.93 | 3.00 | 6.06 |
| **RSA** | B ∪ C | 80.98 | 83.84 | 96.45 | 82.38 | 2.16 | 16.16 |
| **RSA** | A ∪ B ∪ C | 69.06 | **96.97** | 95.40 | 80.67 | 4.77 | 3.03 |
| **ECDSA** | A ∪ B | 63.45 | 90.58 | 95.75 | 74.63 | 3.87 | 9.42 |
| **ECDSA** | A ∪ C | 69.33 | 81.88 | 96.25 | 75.08 | 2.69 | 18.12 |
| **ECDSA** | B ∪ C | 77.27 | 86.23 | 97.30 | 81.51 | 1.88 | 13.77 |
| **ECDSA** | A ∪ B ∪ C | 63.46 | **95.65** | 95.90 | 76.30 | 4.08 | 4.35 |
| **ECDH** | A ∪ B | 48.47 | 84.95 | 95.10 | 61.72 | 4.40 | 15.05 |
| **ECDH** | A ∪ C | 59.57 | 90.32 | 96.70 | 71.79 | 2.99 | 9.68 |
| **ECDH** | B ∪ C | 67.67 | 96.77 | 97.70 | 79.65 | 2.25 | 3.23 |
| **ECDH** | A ∪ B ∪ C | 50.83 | **98.92** | 95.50 | 67.15 | 4.67 | 1.08 |

## What do we gain by combining the tools?

In the mixed strategy, we combine A and C for RSA, and B and C for ECDSA and ECDH.

### Overall results

| Strategy | Alerts | TP | TN | FP | FN |
| :--- | ---: | ---: | ---: | ---: | ---: |
| A ∪ B | 620 | 379 | 5,330 | 241 | 50 |
| A ∪ C | 544 | 383 | 5,410 | 161 | 46 |
| B ∪ C | 492 | 375 | 5,454 | 117 | 54 |
| A ∪ B ∪ C | **667** | **416** | 5,320 | 251 | 13 |
| Mixed | **527** | **395** | 5,439 | 132 | 34 |

### Overall metrics (%)

| Strategy | Precision | Recall | Accuracy | F1 | FPR | FNR |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| A ∪ B | 61.13 | 88.34 | 95.15 | 72.26 | 4.33 | 11.66 |
| A ∪ C | 70.40 | 89.28 | 96.55 | 78.73 | 2.89 | 10.72 |
| B ∪ C | 76.22 | 87.41 | 97.15 | 81.43 | 2.10 | 12.59 |
| A ∪ B ∪ C | 62.37 | **96.97** | 95.60 | 75.91 | 4.51 | 3.03 |
| Mixed | 74.95 | **92.07** | 97.23 | 82.64 | 2.37 | 7.93 |

When we combine the alerts from all three tools, we observe a gain in coverage and a reduction in the total estimated cost in the simulation, considering the financial risks associated with false negatives.

However, this gain comes at the expense of operational efficiency. The increase in recall is accompanied by a disproportionate rise in false positives.

**Of the 140 additional alerts compared with the mixed strategy, only 21 correspond to true detections.**

The organization therefore needs to assess the extent to which the gain in coverage justifies the additional resources required to validate the cryptographic inventory.

We also need to keep in mind that even with the tools combined, some cases will remain invisible if we do not carry out the migration intelligently.

Accuracy stays above 95% for every strategy because about 93% of the file and algorithm pairs contain no cryptography: a tool that never raises an alert would already score 92.85%. That is why we focus on precision, recall and F1.

### Does the choice hold on the test sample?

| Strategy | Alerts | TP | FP | FN | Precision | Recall | F1 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A ∪ B | 325 | 212 | 113 | 28 | 65.23 | 88.33 | 75.04 |
| A ∪ C | 299 | 213 | 86 | 27 | 71.24 | 88.75 | 79.04 |
| B ∪ C | 247 | 206 | 41 | 34 | 83.40 | 85.83 | **84.60** |
| A ∪ B ∪ C | 346 | **229** | 117 | **11** | 66.18 | **95.42** | 78.16 |
| Mixed | 271 | 210 | 61 | 30 | 77.49 | 87.50 | 82.19 |

When we combine the alerts from all three tools, recall rises from 92.07% to 96.97%, and missed cases fall from 34 to 13.

At 10 minutes per alert, reviewing the 140 extra alerts takes 23 h 20 min: about 67 minutes for each of the 21 extra real cases found. The full union pays off whenever one missed asset costs more than reviewing about six false alarms (119 extra false positives to avoid 21 false negatives). A missed ECDH in a key exchange, exposed to harvest now, decrypt later, is likely to cost far more than one hour of an analyst's time.

Even so, the full union still leaves 13 cases that no tool found. In a real environment, there is no reference set to reveal them. Estimating what no scanner can see is the subject of the next post.

### What does the organization need to decide?

1. How much can I afford to pay?
2. Which metrics does my company want to prioritize?
3. Is it worth carrying out the migration in-house, or should we outsource it?

4. How can we estimate what the scanner cannot see?

[fig-1]: images/reference_algorithms_venn.png
[fig-2]: images/tool_a_alerts_venn.png
[fig-3]: images/tool_b_alerts_venn.png
[fig-4]: images/tool_c_alerts_venn.png
[fig-5]: images/tool_a_selection_confusion_matrix.png
[fig-6]: images/tool_b_selection_confusion_matrix.png
[fig-7]: images/tool_c_selection_confusion_matrix.png
