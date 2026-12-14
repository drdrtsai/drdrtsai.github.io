---
layout: post
title: "Vaccine schedule intensity and autism prevalence across countries: a reproduction and reanalysis of Coccia (2026)"
date: 2026-12-14
description: A recent study in Autism reported that countries with more intensive infant vaccination schedules have higher autism prevalence. The association depends on which 12 countries were chosen, and it largely reflects differences between the regions those countries come from.
og_image: /assets/img/blog/coccia_fig_all_countries.png
related_posts: false
---

A study recently published in *Autism* ([Coccia, 2026](https://journals.sagepub.com/doi/10.1177/13623613261493635)) reported that countries with more intensive infant vaccination schedules have higher autism prevalence rates. The analysis included 12 high-income countries, chosen by “separating countries located at the upper and lower ends of the distribution of reported autism rates across advanced economies” (p. 4). Across these countries, autism prevalence was about 0.16% higher for every 1% higher value of a vaccine schedule index.

In a preprint I recently submitted to *medRxiv*, I reproduced the study's data and reanalyzed it. I asked two questions: does the same model give the same answer in other sets of countries, and if not, why do *these* 12 countries give the positive and statistically significant association that they did?

## Coccia's (2026) study

The exposure is an "Age-adjusted Vaccine Burden Index" (BIV12) for the first year of life,

$$\text{BIV}_{12} = \frac{V \times D / 12}{AA},$$

where *V* is the number of vaccines, *D* the number of doses, and *AA* the mean age in months at vaccination appointments. Coccia (2026) did not give the counting rules or the per-country values, so I rebuilt the index for every country from the WHO immunization schedule database. There are many defensible ways to count vaccines, doses and ages. (I tried 1,536 different combinations and come very close to reproducing all of the estimates in the published article.) The outcome is modeled autism prevalence per 100,000 from World Population Review, a website that republishes modeled estimates from the Global Burden of Disease (GBD) Study.

As in Coccia’s adjusted model, I regressed log autism prevalence on the log of the index and log vaccination coverage in 2020 (from WHO/UNICEF estimates).

## The estimate in Coccia’s (2026) 12 countries vs. all countries with data

The regression model fitted to Coccia's (2026) 12 countries gives an estimated elasticity of 0.155 (95% CI 0.067 to 0.244; P=0.003), reasonably close to his published estimate of 0.16. When fitted to the entire sample of 195 countries with data, I get an estimated elasticity of 0.022 (95% CI -0.048 to 0.093; P=0.54).

The reason for this discrepancy is because Coccia's (2026) 12 countries sit at two ends of a diffuse cloud of observations in which there is little overall relationship between country-level vaccine schedule intensity and autism prevalence.

<img src="{{ '/assets/img/blog/coccia_fig_all_countries.png' | relative_url }}" class="img-fluid" alt="Log autism prevalence against log BIV12 in 195 countries, with Coccia's 12 countries highlighted and colored by GBD region">

## How unusual are these 12 countries?

One way to answer this question is to check: if 12 countries were drawn at *random*, how often would they show an association as strong as the one estimated from the regression model fitted to Coccia's (2026) 12 countries? I drew 1,000 random sets of 12 from each of three pools (all countries, high-income countries, and OECD members) and fitted the same model to each set. Only 7% of the random sets give a positive association with P&lt;0.05, a little more than the 2.5% expected by chance. And only 0.6% give a *t* statistic as large as the one generated from Coccia's (2026) 12 countries (3.96).

<img src="{{ '/assets/img/blog/coccia_fig_random_sets.png' | relative_url }}" class="img-fluid" alt="Histogram of t statistics in 3,000 random sets of 12 countries, with the t statistic for Coccia's 12 countries marked">

## The extreme-groups design

Coccia (2026) did not pick 12 countries at random. He took the countries at the top and bottom of the autism ranking. I applied that design—the *k* highest and *k* lowest countries by autism prevalence for *k* = 3 to 10—to seven pools of countries. None of the 55 designs gives a positive association at P&lt;0.05. Three give a negative one, all in the WHO European Region.

<img src="{{ '/assets/img/blog/coccia_fig_extreme_groups.png' | relative_url }}" class="img-fluid" alt="Elasticities from the extreme-groups design applied to seven pools of countries, k = 3 to 10">

## Why Coccia (2026) gets the result that he does

The GBD estimates come from a hierarchical model in which countries with little data are pulled toward the value for their region. As a result, GBD region alone accounts for 90% of the variation in the (log) autism estimates across countries. Coccia's (2026) 12 countries come from just four GBD regions. All six of his lower-autism countries are in Western Europe, which happens to be the region with both the lowest autism estimates and the lowest index values of the four regions.

| GBD region | Countries | Mean autism prevalence per 100,000 | Mean BIV12 |
|:--------------|:-----------------------------|-------------------:|------:|
| High-income Asia Pacific | Japan, South Korea, Singapore | 1,310 | 4.85 |
| High-income North America | Canada, United States | 984 | 4.85 |
| Australasia | Australia | 942 | 2.19 |
| Western Europe | Denmark, Finland, United Kingdom, Italy, Norway, Sweden | 786 | 0.78 |

Adding GBD-region fixed effects to the model compares each country only with others in the same region. Within regions, the elasticity among Coccia's (2026) 12 countries is -0.056 (95% CI -0.258 to 0.145; P=0.52), and across all countries it is 0.001 (95% CI -0.038 to 0.039; P=0.97). Thus, the positive and statistically significant association in the 12 countries reflects differences between the regions they were drawn from.

## Summary

Coccia's (2026) decision to select countries from the two ends of the autism ranking produced an association that does not appear across all countries with data, is rare among random sets of 12 countries, and does not recur when the same design is applied to other pools of countries. Because the autism estimates are largely regional, estimating the vaccine burden-autism prevalence association in the 12 countries amounts to a comparison of four GBD regions. My forthcoming *medRxiv* preprint contains the full analysis, including my reproduction of Coccia's estimates and further interrogation of his analysis.

### Reference

Coccia M. Autism prevalence associated with higher-intensity childhood vaccination schedules: cross-country evidence. Autism. 2026 Dec 1:13623613261493635. doi: [10.1177/13623613261493635](https://doi.org/10.1177/13623613261493635). Epub ahead of print.
