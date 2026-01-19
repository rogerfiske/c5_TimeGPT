# c5_TimeGPT

**Time Series Forecasting Experiment Using Nixtla TimeGPT**

Exploring the use of TimeGPT foundation model for predicting parts demand in a lottery-style selection system.

## Project Overview

This project investigates whether TimeGPT (a pre-trained foundation model for time series) can outperform traditional ML approaches for predicting which parts will be needed next.

### Goals

1. **Pool Prediction:** Predict a pool of 27 most likely parts for the next day
   - Success: How many of the actual 5 parts are captured in the pool?

2. **Set Prediction:** Generate multiple sets of 5 most likely parts
   - Success: Accuracy of predicted sets vs. actual

### Baseline to Beat

Prior ML experiments achieved:
- 5/5 captured: 15.40%
- 4-5/5 captured: 51.00%
- 3-5/5 captured: 83.00%

## Data

Located in `data/raw/`:

| File | Description |
|------|-------------|
| `CA5_matrix.csv` | California - target state (6,318 rows, 2008-2025) |
| `CA5_aggregated_matrix.csv` | Multi-state consensus signal |
| `MD5_matrix.csv` | Maryland supporting data |
| `MI5_matrix.csv` | Michigan supporting data |
| `MO5_matrix.csv` | Missouri supporting data |
| `NY5_matrix.csv` | New York supporting data |
| `OH5_matrix.csv` | Ohio supporting data |

### Data Format

Each matrix file contains:
- `date` - Date column (M/D/YYYY format)
- `L_1` to `L_5` - Part IDs selected (integers 1-39, ascending order)
- `P_1` to `P_39` - Binary indicators (1 if part was selected, 0 otherwise)

See `docs/CA5_aggregated_matrix_technical_spec.md` for full documentation.

## Technical Approach

### Phase 1 (MVP)
- Test TimeGPT on CA5_matrix.csv alone
- Compare L-column vs P-column prediction approaches
- Validate if TimeGPT works for discrete/binary time series

### Phase 2 (Growth)
- Add other states as exogenous variables
- Measure multi-state correlation benefit
- Fine-tune if Phase 1 shows promise

## Project Status

**Current Phase:** PRD Development (64% complete)

See `docs/Start_Here_Tomorrow_2026-01-19.md` for continuation instructions.

## Key Documents

| Document | Location |
|----------|----------|
| PRD (in progress) | `_bmad-output/planning-artifacts/prd.md` |
| Data Technical Spec | `docs/CA5_aggregated_matrix_technical_spec.md` |
| Session Summary | `docs/Session_summary_2026-01-19.md` |
| Project Memories | `CLAUDE.md` |

## Setup (Coming Soon)

```bash
# Install dependencies
pip install nixtla pandas

# Set API key
export NIXTLA_API_KEY="your-api-key-here"

# Run prediction (not yet implemented)
python src/predict.py
```

## Repository

GitHub: https://github.com/rogerfiske/c5_TimeGPT

## Author

dcog99 (rogerfiske)

---

*This project uses the BMAD Method for development workflow management.*
