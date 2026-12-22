# IITG.ai Square One — Chess Elo Prediction

**Participant:** [Your full name]  
**IITG roll number:** [Add your roll number]

## Approach
Task 1 predicts the White and Black player Elo ratings from supplied chess game logs. The notebook audits the raw data, cleans target ratings and categorical fields, extracts move-sequence features from UCI and SAN notation, validates with a group-based split by `game_id`, and trains separate CatBoost regressors for the two targets.

## Files
- `task1/solution.ipynb` — complete reproducible workflow
- `task1/submission.csv` — generated predictions in sample submission order
- `task1/requirements.txt` — Python dependencies

## Reproduction
Place the competition's `train.csv`, `test.csv`, and `sample_submission.csv` in the `task1/` working directory, install the requirements, and run the notebook top-to-bottom.

No external PGN archive or online player-rating lookup is used.
