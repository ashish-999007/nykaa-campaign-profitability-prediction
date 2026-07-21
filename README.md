# nykaa-campaign-profitability-prediction
Predicting digital marketing campaign profitability using ML classification models
# Predicting Digital Marketing Campaign Profitability

CIA-2 Predictive Analytics Project (Marketing Domain) — MBA

## Business Problem
Nykaa runs 55,555+ digital campaigns across WhatsApp, YouTube, Instagram, Email and paid ads.
~24% end with negative ROI. This project predicts whether a campaign will be profitable
(ROI > 0) so unprofitable campaigns can be flagged early, before budget is exhausted.

## Approach
Binary classification — target derived as Campaign_Success = 1 if ROI > 0, else 0.
Leakage prevention: ROI and Revenue dropped from features. Stratified 80/20 split,
class_weight='balanced', random_state=42 (fully reproducible).

## Model Comparison Leaderboard (ranked by F1)
| Rank | Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|------|-------|----------|-----------|--------|-----|---------|
| 1 | Random Forest | 0.9127 | 0.9208 | 0.9684 | 0.9440 | 0.9661 |
| 2 | Gradient Boosting | 0.9117 | 0.9225 | 0.9648 | 0.9432 | 0.9675 |
| 3 | Logistic Regression | 0.8962 | 0.9584 | 0.9026 | 0.9296 | 0.9677 |
| 4 | Decision Tree | 0.8826 | 0.9609 | 0.8814 | 0.9194 | 0.9587 |

## Key Finding
Profitability is driven by acquisition cost (~39% importance) and funnel depth
(Conversions > Leads > Clicks > Impressions) — not by channel or audience choice.

## Repository Contents
- `Nykaa_Campaign_Profitability_Classification.ipynb` — full source code (Google Colab, Python, scikit-learn)
- `nykaa_campaign_data.csv` — dataset (55,555 rows × 16 columns, Kaggle)
- `Nykaa_Campaign_Project_Report.pdf` — project report
- `Nykaa_Campaign_Profitability_Presentation.pptx` — presentation deck

## How to Run
Open the notebook in Google Colab, upload the CSV, then Runtime → Run all (~2 min).
