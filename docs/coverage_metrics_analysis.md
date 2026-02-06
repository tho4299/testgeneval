# TestGenEval Coverage Metrics - Deep Analysis

## Table of Contents
1. [Overview Pipeline](#1-overview-pipeline)
2. [How Coverage is Measured Per Prediction](#2-how-coverage-is-measured-per-prediction)
3. [How `full_av_coverage` and `full_av_pass_coverage` are Calculated](#3-how-full_av_coverage-and-full_av_pass_coverage-are-calculated)
4. [How `pass@k` is Calculated](#4-how-passk-is-calculated)
5. [Summary-Level Aggregation](#5-summary-level-aggregation)
6. [Completion Settings (first/last/extra) vs Full](#6-completion-settings)
7. [Guide: Extracting pass@1 for Your Own Project](#7-guide-extracting-pass1-for-your-own-project)

---

## 1. Overview Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TESTGENEVAL EVALUATION PIPELINE                   │
└─────────────────────────────────────────────────────────────────────┘

  ┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
  │   Model AI   │────>│  predictions.    │────>│  run_evaluation  │
  │  (Inference) │     │     jsonl        │     │      .py         │
  └──────────────┘     └──────────────────┘     └────────┬─────────┘
                                                         │
                       For each instance × each setting  │
                       (full, first, last, extra)        │
                                                         ▼
                                              ┌──────────────────┐
                                              │  Docker Container │
                                              │  evaluate_        │
                                              │  instance.py      │
                                              └────────┬─────────┘
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │  Run test with   │
                                              │  coverage.py     │
                                              │  + pytest        │
                                              └────────┬─────────┘
                                                       │
                                              Writes to .eval.log:
                                              - CoverageLOG: XX%
                                              - TestsTime: XX
                                              - MutationLOG: XX%
                                              - TESTS_PASSED/FAILED
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │  generate_report │
                                              │      .py         │
                                              └────────┬─────────┘
                                                       │
                                    ┌──────────────────┼──────────────────┐
                                    ▼                  ▼                  ▼
                            model_full.json   model_summary.json   model_report.json
                            (per-instance)    (aggregated)         (categories)
```

---

## 2. How Coverage is Measured Per Prediction

### Step-by-step in Docker (`context_manager.py:run_tests_task`)

```
┌─────────────────────────────────────────────────────────────────┐
│                   PER-PREDICTION EXECUTION                       │
└─────────────────────────────────────────────────────────────────┘

  Prediction #i (a generated test file)
         │
         ▼
  ┌──────────────────┐
  │ Write test to    │    task_instance["test_file_path"]
  │ test file        │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ Run: pytest      │    test_cmd (with coverage instrumentation)
  │ (or test runner) │
  └────────┬─────────┘
           │
     returncode == 0?
      ╱           ╲
    YES             NO
     │               │
     ▼               ▼
  ┌────────┐    ┌────────────┐
  │PASSED  │    │ FAILED     │
  │        │    │            │
  │coverage│    │coverage=-1 │  ◄── sentinel value, means "no data"
  │json    │    │            │
  │extract │    └────────────┘
  └───┬────┘
      │
      ▼
  coverage = file_data['summary']['percent_covered']
  e.g., 75.5 (percent of source lines covered)

  Written to log: "CoverageLOG: 75.5%"
```

### Key Insight
**Coverage is ONLY recorded for PASSING tests.** If a test fails, coverage = -1.

Source: `swebench_utils.py:104-111`
```python
if "CoverageLOG" in config:
    coverage = (
        float(config.split("CoverageLOG: ")[1].split("%")[0])
        if test_passed        # ◄── ONLY if test passed
        else -1               # ◄── Failed test → -1
    )
else:
    coverage = -1             # ◄── No coverage data → -1
```

---

## 3. How `full_av_coverage` and `full_av_pass_coverage` are Calculated

### Per-Instance Level (`swebench_utils.py:add_execution_metric`)

Given N predictions for one instance in "full" setting:

```
┌──────────────────────────────────────────────────────────────────┐
│  EXAMPLE: Instance "django-123" with 5 predictions               │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Prediction #1: test PASSED  → coverage = 75.5%                 │
│  Prediction #2: test FAILED  → coverage = -1    (excluded)      │
│  Prediction #3: test PASSED  → coverage = 82.3%                 │
│  Prediction #4: test FAILED  → coverage = -1    (excluded)      │
│  Prediction #5: test PASSED  → coverage = 90.0%                 │
│                                                                  │
│  metric_ds = [75.5, -1, 82.3, -1, 90.0]                        │
│                                                                  │
│  Step 1: Filter out -1 values (non-negative only)               │
│  metric_non_negative = [75.5, 82.3, 90.0]                       │
│                                                                  │
│  Step 2: Compute averages                                        │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ full_av_coverage = mean(metric_non_negative)            │    │
│  │                  = (75.5 + 82.3 + 90.0) / 3             │    │
│  │                  = 82.6                                  │    │
│  │                                                         │    │
│  │ Default if empty: 0                                     │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ full_av_pass_coverage = mean(metric_non_negative)       │    │
│  │                      = (75.5 + 82.3 + 90.0) / 3        │    │
│  │                      = 82.6                             │    │
│  │                                                         │    │
│  │ Default if empty: -1                                    │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### CRITICAL FINDING

**`full_av_coverage` and `full_av_pass_coverage` compute THE SAME VALUE!**

The only difference is their default when no tests pass:

| Metric | Formula | Default (no passing tests) |
|--------|---------|---------------------------|
| `full_av_coverage` | `mean(coverages where coverage >= 0)` | `0` |
| `full_av_pass_coverage` | `mean(coverages where coverage >= 0)` | `-1` |

**Why are they the same?** Because coverage is ONLY recorded for passing tests (see Section 2). So filtering "non-negative" is already equivalent to filtering "passing tests only." The two metrics are redundant for the "full" setting.

Source code (`swebench_utils.py:229-245`):
```python
def add_execution_metric(eval_sm, final_results, setting, baseline_info, metric_name):
    metric_ds = eval_sm[setting][metric_name]
    metric_non_negative_1 = [
        metric_ds[i] for i in range(len(metric_ds)) if metric_ds[i] >= 0
    ]

    if "full" in setting:
        # full_av_coverage
        final_results[f"{setting}_av_{metric_name}"] = (
            sum(metric_non_negative_1) / len(metric_non_negative_1)
            if len(metric_non_negative_1) > 0
            else 0          # ◄── difference: default = 0
        )
        # full_av_pass_coverage
        final_results[f"{setting}_av_pass_{metric_name}"] = (
            sum(metric_non_negative_1) / len(metric_non_negative_1)
            if len(metric_non_negative_1) > 0
            else -1         # ◄── difference: default = -1
        )
```

### Visual Diagram of the Calculation

```
    Predictions for one instance (full setting, N=5)
    ┌─────┬─────┬─────┬─────┬─────┐
    │ P1  │ P2  │ P3  │ P4  │ P5  │
    │PASS │FAIL │PASS │FAIL │PASS │
    │75.5%│ -1  │82.3%│ -1  │90.0%│
    └──┬──┴──┬──┴──┬──┴──┬──┴──┬──┘
       │     │     │     │     │
       │     ╳     │     ╳     │     ← Filter: remove -1
       │           │           │
       ▼           ▼           ▼
    ┌──────────────────────────────┐
    │ non_negative = [75.5, 82.3,  │
    │                 90.0]        │
    └──────────────┬───────────────┘
                   │
                   ▼
    ┌──────────────────────────────┐
    │ full_av_coverage      = 82.6 │  (default 0 if empty)
    │ full_av_pass_coverage = 82.6 │  (default -1 if empty)
    └──────────────────────────────┘
         ▲
         │
         └── SAME VALUE, different defaults
```

---

## 4. How `pass@k` is Calculated

### Per-Instance Level (`swebench_utils.py:331-341`)

```
    Predictions for one instance (full setting, N=5)
    ┌─────┬─────┬─────┬─────┬─────┐
    │ P1  │ P2  │ P3  │ P4  │ P5  │
    │PASS │FAIL │PASS │FAIL │PASS │
    │True │False│True │False│True │
    └──┬──┴──┬──┴──┬──┴──┬──┴──┬──┘
       │     │     │     │     │
       ▼     ▼     ▼     ▼     ▼

    pass@1:  any([True])           = True  (1)    ← Did prediction #1 pass?
    pass@5:  any([T, F, T, F, T]) = True  (1)    ← Did ANY of first 5 pass?

    avg_pass@1: sum([True]) / 1          = 1.0   ← Fraction passing in first 1
    avg_pass@5: sum([T,F,T,F,T]) / 5    = 0.6   ← Fraction passing in first 5
```

### Important: This is NOT the standard pass@k estimator!

The standard pass@k (from the "Evaluating Large Language Models Trained on Code" paper, Chen et al. 2021) uses:

```
pass@k = 1 - C(n-c, k) / C(n, k)
```

Where n = total samples, c = correct samples, C = combinations.

**TestGenEval uses a simpler definition:**
```
pass@k = any(tests_passed[:k])   # Did any of the first k predictions pass?
```

This is order-dependent and simpler. It's essentially: "If I generate k tests, does at least one pass?"

### Source code:
```python
for k in VALID_K:  # [1, 5, 10, 100]
    if len(tests_passed) >= k:
        final_results[f"{setting}_pass_at_{k}"] = any(tests_passed[:k])
    if len(tests_passed) >= k:
        final_results[f"{setting}_avg_pass_at_{k}"] = sum(
            tests_passed[:k]
        ) / len(tests_passed[:k])
```

---

## 5. Summary-Level Aggregation

### How per-instance metrics become model-level metrics (`swebench_utils.py:460-478`)

```
    ┌──────────────────────────────────────────────────────────┐
    │           MODEL-LEVEL SUMMARY AGGREGATION                 │
    ├──────────────────────────────────────────────────────────┤
    │                                                          │
    │  Instance 1: full_pass_at_1 = True  (1)                 │
    │  Instance 2: full_pass_at_1 = False (0)                 │
    │  Instance 3: full_pass_at_1 = True  (1)                 │
    │  Instance 4: full_pass_at_1 = True  (1)                 │
    │  Instance 5: full_pass_at_1 = False (0)                 │
    │  ...                                                     │
    │  Instance M: full_pass_at_1 = True  (1)                 │
    │                                                          │
    │  Summary full_pass_at_1 = mean([1,0,1,1,0,...,1])       │
    │                        = fraction of instances where     │
    │                          first prediction passes         │
    │                                                          │
    ├──────────────────────────────────────────────────────────┤
    │                                                          │
    │  Instance 1: full_av_coverage = 82.6                    │
    │  Instance 2: full_av_coverage = 0    (no passing tests) │
    │  Instance 3: full_av_coverage = 91.2                    │
    │  Instance 4: full_av_coverage = 0    (excluded: == -1)  │
    │  ...                                                     │
    │                                                          │
    │  Summary full_av_coverage = mean([82.6, 0, 91.2, ...])  │
    │         (excludes -1 values, includes 0 values)          │
    │                                                          │
    └──────────────────────────────────────────────────────────┘
```

Source code:
```python
total_metrics: Dict[str, list] = {}
for fn in report_net:
    for key in report_net[fn]:
        if key not in total_metrics:
            total_metrics[key] = []
        total_metrics[key].append(report_net[fn][key])

for met in total_metrics:
    cleansed_metrics = [e for e in total_metrics[met] if e != -1]
    summary[met] = sum(cleansed_metrics) / len(cleansed_metrics)
```

### Key difference between `full_av_coverage` and `full_av_pass_coverage` at summary level

At per-instance level they compute the same value. But at summary level:

- `full_av_coverage` defaults to `0` when no tests pass → included in summary average → **lowers the average**
- `full_av_pass_coverage` defaults to `-1` when no tests pass → **excluded** from summary average

```
    ┌─────────────────────────────────────────────────────────────┐
    │  Example with 3 instances:                                   │
    │                                                              │
    │  Instance A: 2/3 tests pass → av_cov=80,     av_pass_cov=80 │
    │  Instance B: 0/3 tests pass → av_cov=0,      av_pass_cov=-1 │
    │  Instance C: 1/3 tests pass → av_cov=65,     av_pass_cov=65 │
    │                                                              │
    │  Summary full_av_coverage:                                   │
    │    cleansed = [80, 0, 65]  (0 is NOT excluded)              │
    │    mean = (80 + 0 + 65) / 3 = 48.33                         │
    │                                                              │
    │  Summary full_av_pass_coverage:                               │
    │    cleansed = [80, 65]     (-1 IS excluded)                  │
    │    mean = (80 + 65) / 2 = 72.5                              │
    │                                                              │
    │  ┌─────────────────────────────────────────────────────┐    │
    │  │ full_av_coverage      = 48.33  ← penalizes for     │    │
    │  │                                   instances with    │    │
    │  │                                   no passing tests  │    │
    │  │                                                     │    │
    │  │ full_av_pass_coverage = 72.50  ← only measures      │    │
    │  │                                   quality of tests  │    │
    │  │                                   that DO pass      │    │
    │  └─────────────────────────────────────────────────────┘    │
    └─────────────────────────────────────────────────────────────┘
```

**This is the key difference!**
- `full_av_coverage`: "What's the average coverage across ALL instances?" (0 for fully-failed instances)
- `full_av_pass_coverage`: "When tests DO pass, what coverage do they achieve?" (ignores fully-failed instances)

---

## 6. Completion Settings (first/last/extra)

For non-"full" settings, coverage is measured as **improvement over baseline**:

```
    ┌──────────────────────────────────────────────────────────┐
    │  COMPLETION SETTING: "last" (example)                     │
    ├──────────────────────────────────────────────────────────┤
    │                                                          │
    │  Baseline coverage (from gold tests): 60.0%              │
    │  Prediction coverage: 75.5%                              │
    │                                                          │
    │  last_av_coverage_imp_baseline = max(0, 75.5 - 60.0)    │
    │                                = 15.5                    │
    │                                                          │
    │  (If prediction < baseline, improvement is clamped to 0) │
    └──────────────────────────────────────────────────────────┘

    Baseline sources per setting:
    ┌──────────┬───────────────────────────────────────────────┐
    │ Setting  │ Baseline source                               │
    ├──────────┼───────────────────────────────────────────────┤
    │ first    │ 0 (no baseline, generating from preamble)     │
    │ last     │ baseline_covs["last_minus_one"]               │
    │ extra    │ baseline_covs["last"]                         │
    └──────────┴───────────────────────────────────────────────┘
```

---

## 7. Guide: Extracting pass@1 for Your Own Project

If your project only needs `pass@1`, here is the minimal code you need:

### Architecture for pass@1 Only

```
    ┌────────────────┐
    │ Your Test       │     1. Generate N test predictions
    │ Generator       │        per code instance
    └───────┬────────┘
            │
            ▼
    ┌────────────────┐
    │ Run Each Test  │     2. Execute each test, record pass/fail
    │ (pytest, etc.) │
    └───────┬────────┘
            │
            ▼
    ┌────────────────┐
    │ Compute        │     3. pass@1 = any(tests_passed[:1])
    │ pass@1         │        (per instance, then average)
    └───────┬────────┘
            │
            ▼
    ┌────────────────┐
    │ Summary        │     4. model_pass@1 = mean across instances
    │ Aggregation    │
    └────────────────┘
```

### Minimal Extraction Code

```python
"""
Minimal pass@1 computation extracted from TestGenEval.

Key files referenced:
  - swebench_docker/swebench_utils.py:331-337 (per-instance pass@k)
  - swebench_docker/swebench_utils.py:460-478 (summary aggregation)
"""

def compute_pass_at_1_per_instance(tests_passed: list[bool]) -> bool:
    """
    Compute pass@1 for a single instance.

    Args:
        tests_passed: List of booleans, one per prediction.
                      True = test passed, False = test failed.
                      The FIRST element is used for pass@1.

    Returns:
        True if the first prediction passes, False otherwise.

    Source: swebench_utils.py:331-333
        final_results[f"{setting}_pass_at_{k}"] = any(tests_passed[:k])
    For k=1: any(tests_passed[:1]) == tests_passed[0]
    """
    if len(tests_passed) < 1:
        return False
    return any(tests_passed[:1])  # == tests_passed[0]


def compute_avg_pass_at_1_per_instance(tests_passed: list[bool]) -> float:
    """
    Compute avg_pass@1 for a single instance.
    For k=1, this is identical to pass@1.

    Source: swebench_utils.py:334-337
        final_results[f"{setting}_avg_pass_at_{k}"] = sum(tests_passed[:k]) / len(tests_passed[:k])
    """
    if len(tests_passed) < 1:
        return 0.0
    return sum(tests_passed[:1]) / len(tests_passed[:1])


def compute_model_pass_at_1(all_instances_results: dict[str, list[bool]]) -> float:
    """
    Compute model-level pass@1 by averaging across all instances.

    Args:
        all_instances_results: Dict mapping instance_id -> list of booleans.
            Example: {
                "django-123": [True, False, True],
                "flask-456": [False, False, False],
                "requests-789": [True, True, False],
            }

    Returns:
        Model-level pass@1 as a float between 0 and 1.
        Example: (1 + 0 + 1) / 3 = 0.667

    Source: swebench_utils.py:467-478
        for fn in report_net:
            total_metrics[key].append(report_net[fn][key])
        cleansed_metrics = [e for e in total_metrics[met] if e != -1]
        summary[met] = sum(cleansed_metrics) / len(cleansed_metrics)
    """
    pass_at_1_values = []
    for instance_id, tests_passed in all_instances_results.items():
        p1 = compute_pass_at_1_per_instance(tests_passed)
        pass_at_1_values.append(float(p1))

    if len(pass_at_1_values) == 0:
        return 0.0

    return sum(pass_at_1_values) / len(pass_at_1_values)


# ─────────────────────────────────────────────────────────
# USAGE EXAMPLE
# ─────────────────────────────────────────────────────────
if __name__ == "__main__":
    # Simulate results: dict of instance_id -> [pass/fail for each prediction]
    results = {
        "instance_1": [True],          # pass@1 = True
        "instance_2": [False],         # pass@1 = False
        "instance_3": [True],          # pass@1 = True
        "instance_4": [False],         # pass@1 = False
        "instance_5": [True],          # pass@1 = True
    }

    model_p1 = compute_model_pass_at_1(results)
    print(f"Model pass@1 = {model_p1:.2%}")  # 60.00%
```

### What You Need to Implement in Your Project

```
┌─────────────────────────────────────────────────────────────────┐
│     WHAT TO KEEP vs WHAT TO REPLACE                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  FROM TESTGENEVAL (keep the logic):                              │
│  ┌─────────────────────────────────────────────────────┐        │
│  │ 1. Per-instance:                                    │        │
│  │    pass@1 = any(tests_passed[:1])                   │        │
│  │                                                     │        │
│  │ 2. Model-level:                                     │        │
│  │    summary = mean([pass@1 for each instance])       │        │
│  │    (exclude -1 values)                              │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                  │
│  YOUR PROJECT (replace these parts):                             │
│  ┌─────────────────────────────────────────────────────┐        │
│  │ 1. Test execution: Replace Docker + context_manager │        │
│  │    with your own test runner                        │        │
│  │                                                     │        │
│  │ 2. Log parsing: Replace get_logs_eval() with your   │        │
│  │    own result collection                            │        │
│  │                                                     │        │
│  │ 3. Test generation: Replace inference/ with your    │        │
│  │    own model inference                              │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                  │
│  FILES YOU DON'T NEED (if only doing pass@1):                   │
│  ┌─────────────────────────────────────────────────────┐        │
│  │ - Docker infrastructure (run_docker.py, etc.)       │        │
│  │ - Coverage measurement (CoverageLOG parsing)        │        │
│  │ - Mutation testing (MutationLOG, cosmic-ray)        │        │
│  │ - Completion settings (first/last/extra)            │        │
│  │ - Test postprocessing (full_processing)             │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow Comparison

```
  TESTGENEVAL (full):                YOUR PROJECT (pass@1 only):

  Model → N predictions              Model → 1 prediction
       │                                   │
       ▼                                   ▼
  Docker container                    Your test runner
  (evaluate_instance.py)              (subprocess, pytest, etc.)
       │                                   │
       ▼                                   ▼
  .eval.log file                      Direct result
  (CoverageLOG, TESTS_PASSED)        (pass/fail boolean)
       │                                   │
       ▼                                   ▼
  get_logs_eval() parser              Store in dict
       │                                   │
       ▼                                   ▼
  get_eval_report()                   compute_pass_at_1_per_instance()
  (pass@k, coverage, mutation)        (just pass@1)
       │                                   │
       ▼                                   ▼
  get_model_eval_summary()            compute_model_pass_at_1()
  (average across instances)          (average across instances)
```

---

## Appendix: Complete Metric Reference

| Metric Name | Setting | Formula | Meaning |
|------------|---------|---------|---------|
| `full_pass_at_1` | full | `any(passed[:1])` | Did first prediction pass? |
| `full_pass_at_5` | full | `any(passed[:5])` | Did any of first 5 pass? |
| `full_avg_pass_at_1` | full | `sum(passed[:1])/1` | Same as pass_at_1 for k=1 |
| `full_avg_pass_at_5` | full | `sum(passed[:5])/5` | Fraction of first 5 that pass |
| `full_av_coverage` | full | `mean(cov where cov>=0)`, default=0 | Avg coverage (0 if none pass) |
| `full_av_pass_coverage` | full | `mean(cov where cov>=0)`, default=-1 | Avg coverage (excluded if none pass) |
| `full_av_mutation_score` | full | `mean(mut where mut>=0)`, default=0 | Avg mutation score |
| `full_unfiltered_pass_at_1` | full | `any(unfiltered[:1])` | Did ALL generated tests pass? |
| `{s}_av_coverage_imp_baseline` | first/last/extra | `max(0, pred_cov - baseline_cov)` | Coverage improvement |
| `{s}_pass_at_k` | all | `any(passed[:k])` | At least one of first k passes |
