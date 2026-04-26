# README: Revision Notes for Chapter 2
**Student Name:** Ranginov Ngongo
**Thesis Title:** Strategic Management of Cryptocurrency Adoption in Global Finance

## Overview of Changes
This document outlines the specific revisions made to Chapter 2 (formerly Chapter 4) based on the feedback received. The primary focus of this revision was to align the research more closely with the field of Management and to simplify the statistical methods to a Bachelor’s level.

### Key Adjustments:
1. **Chapter Numbering & Title:** Corrected the heading to "Chapter 2" and changed "Methodology" to "Research Methods" to reflect the science vs. application distinction.
2. **Management Alignment:** Rephrased the Research Questions to focus on "Strategic Management" and "Organizational Adaptation" rather than purely financial market dynamics.
3. **Statistical Model (GARCH Removal):** Replaced the GARCH model with a Multiple Linear Regression (OLS) using Dummy Variables. This is more aligned with the management curriculum (referencing Wooldridge, 2019).
4. **Clarification of Terms:** Defined all abbreviations (e.g., CBDC, DeFi) and specified the use of Pearson Correlation.
5. **Rigor Checks:** Added mention of the Jarque-Bera test for normality of errors to ensure the validity of the OLS results.

---

## Revised Content Snippets

### 4.1. Research Aim and Research Questions
This research examines how organizations manage the integration of cryptocurrencies into existing financial systems. Five management-focused questions guide the investigation:
* How do firms adapt their internal financial intermediary processes to incorporate blockchain?
* How do CBDC developments influence the strategic decision-making of financial managers?
* What organizational adaptations are required for traditional banks to compete with DeFi models?
* How does regulatory clarity impact institutional management’s willingness to adopt digital assets?
* What are the long-term strategic implications of crypto adoption for cross-border management?

### 4.3.2. Statistical Analysis
The analysis employs Pearson correlation to examine linear relationships between cryptocurrency and traditional market returns. To assess the impact of specific events, a Multiple Linear Regression (OLS) is utilized:

Rₜ = α + β₁(Stock_Returnₜ) + β₂(Event_Dummyₜ) + εₜ

Where "Event_Dummy" represents CBDC or regulatory announcements. This model follows the standard approach for event studies in management research (Wooldridge, 2019). Residuals were tested for normality using the Jarque-Bera test to ensure model reliability.
