# Amazon ML Challenge 2026: Business Entity Resolution

Match ~1.73M business records from Source 1 against Sources 2 and 3 across countries.

## Approach
1. Text normalization (accent stripping, legal-suffix removal, postal-code extraction)
2. Candidate generation: multi-key blocking with an inverted index and BM25
3. Similarity features (RapidFuzz token sort ratio, Jaro-Winkler)
4. LightGBM matcher with a threshold tuned for F0.5 (precision-weighted)

## Results
- Validation F0.5: ___
- Leaderboard / rank: ___

## Files
- notebooks/final_pipeline.ipynb : training, threshold tuning, inference
- notebooks/full_exploration.ipynb : full experiment history

The competition data is not included. Kaggle notebook: ___

## Team
- Venkatesh A (venkateshangamuthu)
- Rohit Kumar S (rohitkumarsundararajan)
- Sakthivel (sakthivelvelmurugan)


