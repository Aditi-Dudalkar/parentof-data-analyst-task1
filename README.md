# 🎮 Fruit Ninja Gameplay Performance Analysis

## Overview

This project was completed as part of a Data Analyst assessment. The objective was to design meaningful gameplay performance metrics from raw Fruit Ninja session data.

The dataset contains 900 gameplay sessions, where each row represents a single gameplay session performed by a user. While several gameplay metrics are available, the derived performance metrics were intentionally left empty. The goal was to design formulas for these metrics, normalize them, and justify the reasoning behind each calculation.

---

## Dataset

Each gameplay session contains the following raw metrics:

* Gameplay Duration (seconds)
* Fruits Sliced
* Fruits Missed
* Bombs Hit
* Bombs Dodged
* Maximum Combo
* Pause Count
* Retries
* Overall Score

The following derived metrics were designed:

* Accuracy Rate
* Response Rate
* Error Rate
* Persistence Rate
* Consistency Rate

---

## Project Workflow

1. Performed exploratory data analysis (EDA)
2. Checked dataset structure and missing values
3. Designed formulas for each derived performance metric
4. Normalized applicable metrics to a 0–100 scale
5. Visualized metric distributions
6. Explored relationships between derived metrics using correlation analysis

---

# Derived Metrics

## 1. Accuracy Rate

### Objective

Measure how accurately the player interacts with valid targets while avoiding mistakes.

### Formula

```text
Accuracy Rate =
(Fruits Sliced + Bombs Dodged)
-------------------------------------- × 100
Total Gameplay Interactions
```

where,

```text
Total Gameplay Interactions =
Fruits Sliced +
Fruits Missed +
Bombs Hit +
Bombs Dodged
```

### Reasoning

Accuracy should reward successful gameplay while penalizing mistakes.

* Fruits sliced → Correct action
* Bombs dodged → Correct action
* Fruits missed → Incorrect action
* Bombs hit → Incorrect action

The formula therefore measures the percentage of successful gameplay interactions.

---

## 2. Error Rate

### Objective

Measure how frequently the player makes mistakes during gameplay.

### Formula

```text
Error Rate =
(Fruits Missed + Bombs Hit)
-------------------------------------- × 100
Total Gameplay Interactions
```

### Reasoning

Error Rate is the complement of Accuracy Rate. Instead of rewarding correct actions, it measures the proportion of mistakes committed during a session.

---

## 3. Response Rate

### Objective

Estimate how quickly and effectively the player responds to gameplay events.

### Formula

```text
Response Score =
Maximum Combo
-----------------------
1 + Pause Count
```

The score is then normalized using Min-Max Normalization:

```text
(Response Score − Minimum)
-------------------------------- × 100
Maximum − Minimum
```

### Reasoning

The dataset does not contain reaction times or event timestamps. Therefore, response speed cannot be measured directly.

Instead,

* Higher Maximum Combo indicates sustained fast reactions.
* Higher Pause Count interrupts gameplay and negatively affects responsiveness.

This provides a reasonable proxy for player responsiveness.

---

## 4. Persistence Rate

### Objective

Measure the player's willingness to continue playing despite challenges.

### Formula

```text
Persistence Score =
(0.5 × Retries)
+ (0.3 × Normalized Session Duration)
+ (0.2 × Mistake Ratio)
```

where,

```text
Mistake Ratio =
(Fruits Missed + Bombs Hit)
-----------------------------
(Fruits Sliced + 1)
```

The final score is normalized to a 0–100 scale.

### Reasoning

Persistence reflects player determination rather than gameplay skill.

The metric combines:

* Retries → willingness to keep trying
* Session duration → sustained engagement
* Mistake ratio → continuing to play despite errors

Retries receive the highest weight because they most directly represent persistence.

---

## 5. Consistency Rate

### Objective

Measure how stable and reliable the player's performance remains throughout a gameplay session.

### Formula

First,

```text
Good Rate =
(Fruits Sliced + Bombs Dodged + Maximum Combo)
-------------------------------------------------
Session Duration
```

```text
Bad Rate =
(Fruits Missed + Bombs Hit + Pause Count + Retries)
-----------------------------------------------------
Session Duration
```

Then,

```text
Consistency Rate =
Good Rate
----------------------------- × 100
Good Rate + Bad Rate
```

### Reasoning

A consistent player performs well throughout the session while minimizing interruptions and mistakes.

Positive gameplay events contribute to the Good Rate, while mistakes and disruptions contribute to the Bad Rate.

The resulting score represents the proportion of positive gameplay behavior over the entire session.

---

# Assumptions

* The dataset does not provide reaction time or event timestamps, so Response Rate is estimated using Maximum Combo and Pause Count.
* Pause duration is unavailable; only pause frequency is recorded.
* Retries are treated as an indicator of persistence rather than poor performance.
* All derived metrics are normalized to a common 0–100 scale wherever necessary to enable comparison.

---

# Visualizations

The project includes:

* Distribution of Accuracy Rate
* Distribution of Error Rate
* Distribution of Persistence Rate
* Response Rate comparison across users
* Scatter plot of Accuracy Rate vs Consistency Rate
* Correlation analysis between Accuracy and Consistency

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

# Key Takeaways

* Designed interpretable performance metrics from raw gameplay events.
* Applied domain knowledge to translate gameplay behavior into measurable KPIs.
* Used normalization techniques to ensure comparability across metrics.
* Explored metric distributions and relationships through visualization and correlation analysis.
* Documented assumptions where the available data did not directly capture the desired behavior.

---

## Future Improvements

If additional gameplay data were available, the derived metrics could be further refined by incorporating:

* Reaction time for measuring true responsiveness.
* Pause duration instead of pause count.
* Time-series gameplay events to better quantify consistency.
* Difficulty level of each session.
* Event-level timestamps for more accurate behavioral analysis.
