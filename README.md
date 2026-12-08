# Video Service Experiment Design

[Русская версия](README_RU.md) · [Russian notebook](video_service_experiment_design_RU.ipynb) · [English notebook](video_service_experiment_design_EN.ipynb)

## Business objective

The experiment evaluates whether a new recommendation algorithm improves first-visit engagement. The primary metric is the **share of users who view at least four pages in their first session**. Group A receives the existing algorithm and group B receives the new one. The alternative hypothesis specifies a higher successful-first-session rate in group B.

## Metric and hypothesis

The unit of analysis is the user. A first session is successful when it includes at least four page views. A one-sided test assesses whether the new algorithm increases that proportion.

## Data and evaluation design

Historical sessions inform traffic estimates and planning. The sample-size setup uses a **30% baseline**, **3% relative minimum detectable effect**, **0.05 significance level**, and **80% power**. The final comparison uses each user's first session. This aligns the metric denominator with the assignment unit and gives frequent visitors the same weight as other users.

## Checks performed

1. **Design.** Map the recommendation hypothesis to the depth of the first session and calculate the required enrollment per group. Calendar duration depends on the fraction of eligible traffic assigned to the experiment.
2. **Early monitoring.** Compare first-day group sizes, user overlap, device mix, and regions. These checks help identify assignment problems before outcome interpretation.
3. **Final evaluation.** Build the successful-session indicator and compare proportions with a one-sided z-test. Interpret the result in light of actual enrollment because twenty days did not provide the planned sample.

## Experiment result

The first-session analysis covers **30,578 users** from **October 14 to November 2, 2025**. The estimated difference B − A is approximately **−0.11 percentage points**. A one-sided z-test yields **p = 0.5784** at a significance level of 0.05.

| Measure | Group A | Group B |
| --- | ---: | ---: |
| Users analyzed | 15,162 | 15,416 |
| Successful first sessions | 31.57% | 31.47% |
| Planned users per group | 41,041 | 41,041 |

The test does not establish an improvement. Enrollment was below plan, so it cannot rule out an effect of the size assumed in the power calculation.

The linked notebooks show saved results from the original run, including selected aggregate outputs.

![Share of successful first sessions over time](results.png)

## Interpretation

The run does not provide evidence that the new algorithm improved engagement. A follow-up should verify eligible user inflow and whether the intended traffic allocation can reach the planned sample. Raw session logs are excluded.

**Tools.** pandas, statsmodels, and Matplotlib.

## Project materials

- [English notebook](video_service_experiment_design_EN.ipynb)
