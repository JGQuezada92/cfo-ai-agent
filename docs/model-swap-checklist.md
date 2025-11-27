# Model Swap Checklist

A step-by-step guide for safely switching between LLM models in the CFO AI Agent system.

---

## Pre-Swap Checklist

Before changing the `ACTIVE_MODEL` variable:

- [ ] Document current model and performance metrics
- [ ] Ensure new model credentials are configured in n8n
- [ ] Verify new model is available (check API status)
- [ ] Back up current workflow configurations

## Quick Swap (Same Session Testing)

For temporary testing during development:

1. **Go to:** n8n Settings → Variables
2. **Change:** `ACTIVE_MODEL` value
3. **Run:** Test - Model Router workflow
4. **Verify:** Output shows correct `model_used`
5. **Revert:** If issues, change back to original value

## Production Swap Procedure

For changing the default model in production:

### Step 1: Run Evaluation Suite

```
Before switching:
- Run full golden dataset evaluation with CURRENT model
- Record: accuracy %, judge score, latency, cost
```

### Step 2: Test New Model

```
1. Change ACTIVE_MODEL to new model
2. Run same evaluation suite
3. Compare metrics:
   - Accuracy: Should be ≥ 95% of current
   - Judge score: Should be ≥ 95% of current
   - Latency: Should be ≤ 120% of current
   - Cost: Evaluate if justified by quality
```

### Step 3: Validation Criteria

| Metric | Requirement | Pass/Fail |
|--------|-------------|-----------|
| Objective Accuracy | ≥ 95% of current | |
| Judge Score | ≥ 95% of current | |
| Client-Ready Rate | ≥ 95% of current | |
| Latency | ≤ 120% of current | |
| Format Consistency | No parsing errors | |
| Regression Tests | All must pass | |

### Step 4: Staged Rollout

If all criteria pass:

1. **Hour 1-24:** Monitor for errors
2. **Day 2-3:** Run additional test cases
3. **Day 4+:** Full production use

### Step 5: Document Change

Update this log:

| Date | From Model | To Model | Reason | Results |
|------|------------|----------|--------|---------|
| | | | | |

---

## Rollback Procedure

If issues occur after swap:

### Immediate Rollback (< 5 minutes)

1. Go to n8n Settings → Variables
2. Change `ACTIVE_MODEL` back to previous value
3. Test with Test - Model Router workflow
4. Verify functionality restored

### No Code Changes Required

The model-agnostic architecture means rollback is instant - just change the variable.

---

## Adding a New Model

When a new model becomes available:

### Step 1: Create Sub-Workflow

1. Duplicate existing LLM workflow (e.g., copy LLM - Gemini)
2. Rename to new model (e.g., LLM - Gemini-Pro)
3. Update the model ID in the AI node
4. Update the "model_used" value in Format Output node
5. Save and activate

### Step 2: Update Model Router

1. Open Model Router workflow
2. Update "Check Active Model" code to recognize new model name
3. Add new IF branch or expand existing logic
4. Add new Execute Workflow node pointing to new sub-workflow
5. Connect to Standardized Output
6. Save

### Step 3: Update Config

1. Add new model to `config/llm-config.json`
2. Update judge_model_mapping
3. Commit to Git

### Step 4: Test

1. Set ACTIVE_MODEL to new model name
2. Run Test - Model Router
3. Run evaluation suite
4. Document results

---

## Troubleshooting

### Error: "Credential not accessible"

**Cause:** Credential scope doesn't match workflow scope

**Fix:**
1. Delete the credential
2. Open the LLM workflow
3. Create new credential FROM INSIDE the AI model node
4. Save workflow

### Error: "Model not found"

**Cause:** Model ID is incorrect or deprecated

**Fix:**
1. Check provider documentation for current model IDs
2. Update the model ID in the AI node
3. Save and test

### Error: "Variable not reading"

**Cause:** Variable scope doesn't match workflow scope

**Fix:**
1. Ensure all workflows are in the same project
2. Ensure variables are scoped to that project
3. Or use Global scope for variables

---

## Swap History Log

| Date | From | To | Reason | Accuracy | Judge Score | Notes |
|------|------|-----|--------|----------|-------------|-------|
| 2025-11-25 | N/A | gemini | Initial setup | Baseline | Baseline | Phase 1 complete |
| | | | | | | |
