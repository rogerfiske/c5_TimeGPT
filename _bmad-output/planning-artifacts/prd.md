---
stepsCompleted:
  - step-01-init
  - step-02-discovery
  - step-03-success
  - step-04-journeys
  - step-05-domain
  - step-06-innovation
github_repo: https://github.com/rogerfiske/c5_TimeGPT
classification:
  projectType: api_backend
  domain: scientific
  complexity: medium
  projectContext: brownfield
inputDocuments:
  - docs/CA5_aggregated_matrix_technical_spec.md
  - docs/TimeGPT by Nixtla_ A Low-Code Leap in Time Series Forecasting.md
  - data/raw/CA5_matrix.csv
  - data/raw/CA5_aggregated_matrix.csv
  - data/raw/MD5_matrix.csv
  - data/raw/MI5_matrix.csv
  - data/raw/MO5_matrix.csv
  - data/raw/NY5_matrix.csv
  - data/raw/OH5_matrix.csv
workflowType: 'prd'
documentCounts:
  briefs: 0
  research: 0
  projectDocs: 2
  dataFiles: 7
---

# Product Requirements Document - c5_TimeGPT

**Author:** dcog99
**Date:** 2026-01-19

**Project Note:** User dcog99 is not a programmer or trained data scientist/ML engineer. The BMAD agent team will handle all implementation work. Code must be well-documented with clear execution instructions.

## Success Criteria

### User Success

- **Primary Goal**: Predict pool of 27 parts that captures actual 5 parts with higher accuracy than baseline
- **Baseline Performance** (from prior ML experiments on same data):
  - 0 wrong (5/5 captured): 15.40%
  - 1 wrong (4/5 captured): 35.60%
  - 2 wrong (3/5 captured): 32.00%
  - 3+ wrong: 17.00%
- **Target**: Improve on baseline, particularly in 0-1 wrong categories
- **Practical Value**: Partial matches (3-4/5) are valuable for staging/inventory decisions

### Business Success

- Demonstrate TimeGPT feasibility for parts demand forecasting
- Provide actionable predictions for forward staging strategies
- Establish reproducible methodology for ongoing predictions

### Technical Success

- Successful TimeGPT API integration with secure key handling
- Cross-validation stability across rolling windows
- Clear accuracy metrics comparable to baseline experiments
- Documented data pipeline from state matrices to predictions

### Measurable Outcomes

| Metric | Baseline | Target |
|--------|----------|--------|
| 5/5 captured (0 wrong) | 15.40% | > 15.40% |
| 4-5/5 captured (0-1 wrong) | 51.00% | > 51.00% |
| 3-5/5 captured (0-2 wrong) | 83.00% | > 83.00% |

## Product Scope

### MVP - Minimum Viable Product

1. **Data Pipeline**: Load and prepare CA5_matrix.csv for TimeGPT format
2. **Basic Forecasting**: Univariate TimeGPT prediction on CA data
3. **Pool Generation**: Generate ranked pool of 27 most likely parts
4. **Accuracy Evaluation**: Compare against baseline using same 500-event holdout
5. **Secure API Setup**: Environment variable for API key

### Growth Features (Post-MVP)

1. **Multivariate Forecasting**: Add other states (MD, MI, MO, NY, OH) as exogenous variables
2. **Fine-tuning**: Adapt TimeGPT to domain-specific patterns
3. **Set Prediction**: Generate multiple 5-part sets with confidence scores
4. **Cross-validation**: Rolling-window evaluation for stability

### Vision (Future)

1. **Automated Daily Predictions**: Scheduled runs for next-day forecasting
2. **Multi-state Correlation Analysis**: Identify predictive patterns across states
3. **Confidence-weighted Staging**: Inventory recommendations based on prediction confidence

## User Journeys

### Journey 1: dcog99 - First Prediction Run (Primary User - Success Path)

**Opening Scene:** dcog99 has been working with parts forecasting for years, achieving 51% accuracy at 4-5/5 with traditional ML models. He's heard about TimeGPT's foundation model approach and wants to see if it can beat his baseline.

**Rising Action:**
- Receives the completed c5_TimeGPT codebase from BMAD team
- Follows clear README instructions to set up Python environment
- Securely configures TimeGPT API key as environment variable
- Runs the prediction script on CA5_matrix.csv

**Climax:** The evaluation output appears - showing comparison against the 500-event holdout. The numbers tell the story: TimeGPT achieves improved accuracy, beating the 51% baseline.

**Resolution:** dcog99 now has a proven methodology for parts forecasting using TimeGPT. He can use the pool predictions for forward staging decisions with improved confidence.

### Journey 2: dcog99 - Interpreting Results for Staging (Business Application)

**Opening Scene:** It's Monday morning. dcog99 needs to decide which parts to forward-stage for the coming week's demand.

**Rising Action:**
- Runs the daily prediction script
- Reviews the ranked pool of 27 most likely parts
- Examines confidence scores for each part
- Cross-references with current inventory levels

**Climax:** The prediction shows high confidence for specific parts. dcog99 sees these align with recent patterns and makes the staging call.

**Resolution:** Parts arrive at staging locations before demand hits. Fulfillment is faster, costs are lower.

### Journey 3: BMAD Team - Implementation (Developer Journey)

**Opening Scene:** The BMAD team receives the PRD and architecture documents. Clear requirements, defined data formats, explicit success metrics.

**Rising Action:**
- Review CA5_matrix.csv structure and TimeGPT requirements
- Build data transformation pipeline (date/L columns to TimeGPT format)
- Implement secure API key handling
- Create evaluation framework matching baseline methodology

**Climax:** First successful API call returns predictions. Cross-validation shows stable results across rolling windows.

**Resolution:** Clean, documented codebase delivered to dcog99 with clear execution instructions.

### Journey Requirements Summary

| Journey | Capabilities Required |
|---------|----------------------|
| First Prediction Run | Setup docs, environment config, single-command execution, clear output |
| Staging Decisions | Ranked output, confidence scores, interpretable results |
| Implementation | Clean data specs, API integration patterns, evaluation framework |

## Domain-Specific Requirements

### Validation Methodology

- **Holdout Evaluation**: Use same 500 most recent events as baseline experiments
- **Metric Consistency**: Report accuracy in same categories (0-5 wrong)
- **Baseline Comparison**: Direct comparison to prior ML experiment results
- **Statistical Significance**: Document if improvements are meaningful vs. noise

### Reproducibility Requirements

- **Random Seed Control**: Fix seeds where applicable for reproducible results
- **Version Pinning**: Lock Python package versions (nixtla, pandas, etc.)
- **Data Versioning**: Document exact data snapshot used (date range, row counts)
- **Environment Documentation**: Clear requirements.txt or environment.yaml

### Computational Constraints

- **API Cost Management**: Monitor TimeGPT API usage and costs
- **Rate Limiting**: Handle API rate limits gracefully
- **Batch Processing**: Process predictions efficiently to minimize API calls
- **Error Handling**: Graceful degradation if API unavailable

### Data Integrity

- **Input Validation**: Verify data format before API calls
- **Date Continuity**: Handle gaps in date sequences per technical spec
- **Value Range Checks**: Ensure P_1-P_39 values are within expected 0-6 range
- **L_* Ordering**: Maintain ascending order invariant (L_1 < L_2 < L_3 < L_4 < L_5)

## Innovation & Validation Strategy

### Innovation Type

**Application Innovation** - Using an existing foundation model (TimeGPT) in a novel domain (lottery-style parts demand forecasting) with a unique multi-state correlation approach.

### Phased Validation Approach

| Phase | Focus | Comparison | Question Answered |
|-------|-------|------------|-------------------|
| **Phase 1 (MVP)** | CA5_matrix.csv only (univariate) | TimeGPT vs. ML baseline | Does foundation model beat traditional ML? |
| **Phase 2 (Growth)** | Add MD, MI, MO, NY, OH as exogenous variables | Multi-state vs. CA-only TimeGPT | Do other states add predictive signal? |

### Phase 1 Validation (MVP)

- Run TimeGPT on CA data alone
- Compare against 51% baseline (4-5/5 captured)
- Report accuracy across all 0-5 wrong categories
- Determine if foundation model approach is viable

### Phase 2 Validation (Growth)

- Add other state matrices as exogenous variables
- Measure incremental accuracy gain
- Identify which states correlate most with CA
- Assess if added complexity justifies improvement

### Risk Mitigation

- **If Phase 1 fails**: TimeGPT may not suit this domain; document learnings
- **If Phase 2 shows no gain**: Multi-state signals may not help; stick with CA-only model
- **Clear attribution**: Phased approach ensures we know what's working

## Technical Requirements (API Consumer)

### Core Technical Uncertainty

**Critical Question:** TimeGPT is designed for continuous time series forecasting. This experiment tests its applicability to discrete selection prediction.

| Data Type | Values | Challenge |
|-----------|--------|-----------|
| L_1 to L_5 | 1-39 (discrete part IDs) | Not continuous - categorical selection |
| P_1 to P_39 | 0 or 1 (binary) | Binary indicators, not continuous values |

### Data Transformation Options to Test

| Option | Input to TimeGPT | Output Interpretation |
|--------|------------------|----------------------|
| **L-column approach** | Predict L_1, L_2, L_3, L_4, L_5 separately | Round to nearest integer (1-39) |
| **P-column approach** | Predict P_1 through P_39 separately | Rank by predicted value, take top 27 |

### Exogenous Variables Strategy (Phase 2)

- Other states' L_1-L_5 columns as exogenous inputs
- Test correlation: Does NY's L_1 help predict CA's L_1?

### API Integration

- **SDK:** `nixtla` Python package
- **Authentication:** Environment variable `NIXTLA_API_KEY`
- **Tier:** Free trial (sufficient for exploratory testing)
- **Error Handling:** Graceful handling of rate limits and API errors

### Output Format

- Console output for quick iteration
- CSV export with predictions and confidence scores
- Comparison report against baseline metrics

---

**PRD Status:** Step 7 of 11 in progress - paused for session end

