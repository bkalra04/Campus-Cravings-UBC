# 📚 🍜 UBC Food Psychology Study

> **Budget constraints — not mood — drive student food decisions. Academic stress significantly increases delivery orders (p = 0.001), while mood shows no significant effect on spending (p = 0.31).**

A data analysis of how budget, mood, academic stress, and exam periods affect food choices among UBC students. Using student survey data and UBC-specific food options, the study tests whether psychological or financial factors matter more, and how stress affects delivery and comfort food consumption.

## Research Questions:

- Does mood or money have more influence on student food choices?
- How do academic stress and exam periods affect delivery and comfort food consumption?

## Key Findings:

- **Budget > Mood** — budget significantly influences both spending and food type choices (p < 0.05), while mood does not (p = 0.31).
- **Stress → Delivery** — academic stress significantly increases delivery food orders (p = 0.001).
- **Comfort food** — neither stress nor exam periods significantly predict comfort food consumption (p > 0.05).

## Method:

- Cleaned and processed student food behaviour and spending data (n = 35).
- Engineered 12 behavioural indicators covering mood, budget constraints, stress, and comfort food behaviour.
- Built a composite academic stress score from exam periods, study hours, and emotional state.
- Ran 7 statistical tests — t-tests, ANOVA, and chi-square — to validate observed patterns.
- Produced exploratory visualizations of behavioural trends.

## Dataset:

- `students_dataset.csv` — survey responses covering mood, budget, study hours, exam period, and food ordering behaviour
- `food_options_dataset.csv` — UBC-specific food options and pricing

## Limitations:

- **Sample size (n = 35) limits statistical power.** The significant results are robust, but the null findings on comfort food should be read as inconclusive rather than as evidence of no effect — a sample this size may simply be too small to detect a moderate relationship.
- Self-reported survey data is subject to recall and social desirability bias, particularly around spending and emotional state.
- The sample is drawn from one university population, so results do not generalize beyond a comparable student context.
- The composite stress score is a constructed measure, not a validated psychometric instrument.

## Technologies:

Python, pandas, NumPy, matplotlib, seaborn, SciPy, Tableau

