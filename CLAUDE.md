# Project Memories - c5_TimeGPT

This file contains essential context for Claude to continue working on this project.

## User Profile

- **Username:** dcog99
- **GitHub:** rogerfiske
- **Technical Level:** NOT a programmer or trained data scientist/ML engineer
- **Role:** Experiment owner, business decision maker
- **Expectation:** BMAD agent team handles ALL implementation
- **Code Requirement:** Must be well-documented with clear execution instructions

## Project Summary

**c5_TimeGPT** is an experimental project exploring whether Nixtla's TimeGPT foundation model can predict lottery-style parts demand better than traditional ML approaches.

### Core Question

Can a pre-trained time series foundation model (TimeGPT) predict discrete selections from a fixed set of options?

### Critical Technical Uncertainty

TimeGPT is designed for **continuous** time series forecasting (sales, temperature, stock prices). This project's data is **discrete**:

| Column Type | Values | Challenge |
|-------------|--------|-----------|
| L_1 to L_5 | Integers 1-39 | Categorical part IDs, not continuous |
| P_1 to P_39 | Binary 0/1 | Indicator variables, not continuous values |

**This is an exploratory experiment** - we don't know if TimeGPT will work at all.

## Data Structure

### Primary File: CA5_matrix.csv
- **Rows:** 6,318 (2008-09-08 to 2025-12-25)
- **Date Format:** M/D/YYYY
- **L_1 to L_5:** Part IDs selected that day (integers 1-39, ascending order)
- **P_1 to P_39:** Binary indicators (1 = selected, 0 = not selected)
- **Invariant:** L_1 < L_2 < L_3 < L_4 < L_5 (strictly ascending)
- **Row Constraint:** Exactly 5 parts selected per day (sum of P columns = 5)

### Supporting State Files
Same format as CA5, used as potential exogenous variables:
- MD5_matrix.csv (Maryland)
- MI5_matrix.csv (Michigan)
- MO5_matrix.csv (Missouri)
- NY5_matrix.csv (New York)
- OH5_matrix.csv (Ohio)

### Aggregated File: CA5_aggregated_matrix.csv
- P_1 to P_39 contain COUNT of states (0-6) that selected each part
- Useful for consensus signal analysis

## Success Metrics

### Baseline (from prior ML experiments)
```
Pooled 27 Most Likely - 500 event holdout:
  0 wrong (5/5 captured): 15.40%
  1 wrong (4/5 captured): 35.60%
  2 wrong (3/5 captured): 32.00%
  3 wrong (2/5 captured): 14.20%
  4 wrong (1/5 captured):  2.80%
  5 wrong (0/5 captured):  0.00%
```

### Targets
- Beat 51% at 4-5/5 captured
- Beat 83% at 3-5/5 captured
- Any improvement demonstrates viability

## Business Application

Predictions support **forward staging strategies** and **inventory management**:
- Partial matches (3-4/5) are valuable for staging decisions
- High-confidence predictions inform inventory positioning
- Daily prediction capability enables proactive logistics

## Phased Approach

### Phase 1 (MVP)
1. Test TimeGPT on CA5_matrix.csv only
2. Compare two approaches:
   - **L-column:** Predict L_1-L_5 directly, round to integers
   - **P-column:** Predict P_1-P_39, rank by value, take top 27
3. Evaluate against baseline using same 500-event holdout

### Phase 2 (Growth)
1. Add other states as exogenous variables
2. Test if multi-state signals improve CA predictions
3. Fine-tune TimeGPT if Phase 1 shows promise

## API Details

- **Provider:** Nixtla
- **SDK:** `nixtla` Python package
- **Authentication:** Environment variable `NIXTLA_API_KEY`
- **Tier:** Free trial
- **Quickstart:** https://www.nixtla.io/docs/forecasting/timegpt_quickstart

## Project Status

### BMAD Workflow
- **Phase:** 2 (Planning - PRD)
- **PRD Progress:** Step 7 of 11 complete
- **Next:** Step 8 (Scoping)

### Files Created
- `bmad/config.yaml` - Project configuration
- `docs/bmm-workflow-status.yaml` - Workflow tracking
- `_bmad-output/planning-artifacts/prd.md` - PRD (64% complete)

## Agents Consulted (2026-01-19)

1. **BMad Master** - Project initialization
2. **PM (Product Manager)** - PRD creation (last active)

## Key Decisions Made

1. **Project Level:** 1 (Small, 1-10 stories)
2. **No GUI required** - Backend/script only
3. **Phased validation** - MVP first, then multi-state
4. **Exploratory framing** - Testing if approach is even viable

## Important Links

- **GitHub:** https://github.com/rogerfiske/c5_TimeGPT
- **TimeGPT Docs:** https://www.nixtla.io/docs/forecasting/timegpt_quickstart

## Commands to Resume

To continue PRD:
```
/bmad:bmm:workflows:prd
```
Then say: "Continue PRD from step 8"

## Do Not Forget

1. User is NOT a programmer - explain everything clearly
2. TimeGPT may not work for this problem - frame as experiment
3. Baseline comparison is critical - use same 500-event holdout
4. Code must be self-documenting with clear README
5. Environment variable for API key - never hardcode
