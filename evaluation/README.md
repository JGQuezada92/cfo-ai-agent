# Evaluation

This folder contains evaluation workflows and results for the CFO AI Agent system.

## Structure

```
evaluation/
├── results/           # Evaluation output files (gitignored)
│   └── .gitkeep
└── README.md
```

## Evaluation Methodology

### Objective Metrics
- **Ratio Accuracy:** Compare calculated ratios against manually verified expected values
- **Threshold:** Within 1% of expected value = correct

### Qualitative Metrics (LLM-as-a-Judge)
- **Judge Model:** Always use a DIFFERENT model than the one that generated the analysis
- **Scoring:** 0-10 across 6 dimensions (max 60 points)
- **Client-Ready Threshold:** Score ≥ 48/60 (80%)

## Running Evaluations

### Manual Evaluation
1. Run analysis on a test case
2. Compare outputs to expected values in `test-cases/golden-dataset.csv`
3. Record results

### Automated Evaluation (Phase 5)
1. Batch runner loops through golden dataset
2. Agent produces analysis for each test case
3. Judge model scores each output
4. Results logged to `results/` folder

## Results File Format

```json
{
  "evaluation_id": "eval-2025-11-25-001",
  "model_tested": "gemini",
  "judge_model": "claude",
  "timestamp": "2025-11-25T22:00:00Z",
  "results": [
    {
      "test_case_id": "TC001",
      "objective_scores": {
        "current_ratio": {"expected": 1.5, "actual": 1.48, "correct": true},
        ...
      },
      "judge_scores": {
        "completeness": 8,
        "numerical_rigor": 7,
        ...
        "total": 45
      },
      "client_ready": false
    }
  ],
  "summary": {
    "objective_accuracy": 0.85,
    "average_judge_score": 7.2,
    "client_ready_rate": 0.60
  }
}
```

## Target Metrics by Phase

| Phase | Objective Accuracy | Judge Score | Client-Ready |
|-------|-------------------|-------------|--------------|
| Intern (Baseline) | 60-70% | 5.5/10 | 30-40% |
| + Tool Use | 80-85% | 7.0/10 | 55-65% |
| + Reflection | 88-92% | 8.0/10 | 70-80% |
| + Multi-Agent | 92-95% | 8.5/10 | 85-90% |
