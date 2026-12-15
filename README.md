# Acceptance Sampling and OC & AOQ Curve Analysis

## Project Overview

This project explores the application of Acceptance Sampling in Statistical Quality Control (SQC) using Microsoft Excel. It evaluates the effectiveness of different single sampling plans through Operating Characteristic (OC) curves and Average Outgoing Quality (AOQ) curves.

The analysis uses the Poisson distribution to estimate the probability of lot acceptance at varying levels of incoming quality and examines the impact of sample size on inspection effectiveness.

## Project Objectives

- Analyze the relationship between proportion defective and probability of lot acceptance.
- Compare the performance of different acceptance sampling plans.
- Study the effect of sample size on the discriminatory power of OC curves.
- Evaluate average outgoing quality under rectifying inspection.
- Understand the trade-off between inspection effort and quality assurance.

## Tools and Techniques

- Microsoft Excel
- Statistical Quality Control
- Acceptance Sampling
- Poisson Distribution
- Probability Analysis
- Data Visualization

## Methodology

### 1. Operating Characteristic (OC) Curve

The OC curve represents the relationship between the incoming proportion defective and the probability of accepting a lot.

The probability of acceptance is estimated using the cumulative Poisson distribution:

Pa = Σ [(e^(-np) × (np)^r) / r!], for r = 0 to c

Where:

- n = Sample size
- p = Proportion defective
- c = Acceptance number
- Pa = Probability of lot acceptance

The following sampling plans are compared:

| Sampling Plan | Sample Size (n) | Acceptance Number (c) |
|---|---:|---:|
| Plan 1 | 5 | 2 |
| Plan 2 | 20 | 2 |
| Plan 3 | 120 | 2 |

Excel function used: POISSON.DIST

### 2. Average Outgoing Quality (AOQ) Curve

The AOQ curve evaluates the expected outgoing proportion defective under rectifying inspection.

AOQ = p × Pa × (N − n) / N

Where:

- N = Lot size
- n = Sample size
- p = Incoming proportion defective
- Pa = Probability of acceptance

The analysis considers a lot size of 3,000 units and compares sample sizes of 5 and 20, with a constant acceptance number of 2.

## Key Insights

- Increasing the sample size while keeping the acceptance number constant reduces the probability of accepting defective lots at a given incoming defect level.
- Different sampling plans exhibit different levels of discrimination between acceptable and unacceptable quality.
- AOQ curves illustrate the relationship between incoming and outgoing quality under rectifying inspection.
- Sampling plan selection involves balancing inspection effort against the risk of accepting poor-quality lots.

## Model Assumptions and Limitations

- The probability of acceptance is estimated using the Poisson approximation.
- The Poisson approximation is most appropriate when the proportion defective is small and the sample size is sufficiently large.
- Exact binomial or hypergeometric calculations may provide more accurate results for certain sampling plans.
- AOQ calculations assume rectifying inspection, including screening of rejected lots and replacement or correction of defective units.
- The project uses theoretical sampling scenarios rather than actual industrial inspection data.

## Repository Contents

- Acceptance_Sampling_Analysis.xlsx — Excel workbook containing statistical calculations and OC and AOQ curves.
- images/ — Graphical visualizations of sampling plan performance.

## Industrial Applications

- Incoming material inspection
- Manufacturing quality assurance
- Supplier quality evaluation
- Batch acceptance and rejection decisions
- Statistical inspection planning

## Anuj Gupta

Anuj Gupta  
Industrial and Production Engineering  
Dr. B. R. Ambedkar National Institute of Technology, Jalandhar
