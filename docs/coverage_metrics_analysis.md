# TestGenEval Coverage Metrics Analysis

## 1. Tong quan Pipeline

```
+-------------------+     +-------------------+     +--------------------+
|   INFERENCE       |     |  DOCKER EVAL      |     |  REPORT            |
|                   |     |                   |     |                    |
| Model generate    | --> | Run tests trong   | --> | Aggregate metrics  |
| test suites       |     | Docker container  |     | across instances   |
| (k samples)       |     | + coverage + mut  |     |                    |
+-------------------+     +-------------------+     +--------------------+
```

## 2. Coverage Value - Thu thap tu dau?

### Buoc 1: Chay test trong Docker container (`context_manager.py:520-564`)

```
coverage run -m pytest <test_file>
        |
        v
   returncode == 0?
   /            \
  YES            NO
  |               |
  v               v
coverage json   coverage = -1
  |              (FAILED)
  v
Doc coverage.json
  |
  v
file_data['summary']['percent_covered']
  |
  v
Log: "CoverageLOG: XX.XX%"
```

### Buoc 2: Parse log file (`swebench_utils.py:104-111`)

```python
if "CoverageLOG" in config:
    coverage = float(...)   # chi khi test_passed = True
              if test_passed
              else -1       # test failed -> -1
else:
    coverage = -1           # khong co coverage data -> -1
```

**Quy tac quan trong:**
- `coverage >= 0` : Test PASSED va co coverage data
- `coverage == -1` : Test FAILED hoac khong co coverage data

---

## 3. full_av_coverage vs full_av_pass_coverage - SU KHAC BIET

### Ham `add_execution_metric()` (`swebench_utils.py:229-289`)

```
                    Coverage values tu 1 instance
                    [45.2, -1, 67.8, -1, 52.1]
                     ^      ^    ^    ^    ^
                    pass  fail  pass fail  pass

                            |
                            v
              Loc bo gia tri am (< 0)
              metric_non_negative_1 = [45.2, 67.8, 52.1]
                            |
                +-----------+-----------+
                |                       |
                v                       v
        full_av_coverage         full_av_pass_coverage
        = mean(45.2,67.8,52.1)  = mean(45.2,67.8,52.1)
        = 55.03                  = 55.03
        (default: 0 neu rong)   (default: -1 neu rong)
```

### KHAC NHAU O DAU? -> O buoc AGGREGATION!

### Buoc Aggregation (`get_model_eval_summary()` - line 460-478)

```
Instance A: full_av_coverage=55.0,  full_av_pass_coverage=55.0
Instance B: full_av_coverage=0,     full_av_pass_coverage=-1     <-- TAT CA tests failed!
Instance C: full_av_coverage=72.3,  full_av_pass_coverage=72.3
Instance D: full_av_coverage=0,     full_av_pass_coverage=-1     <-- TAT CA tests failed!
Instance E: full_av_coverage=60.0,  full_av_pass_coverage=60.0
```

```
+--------------------------------------------------+
| full_av_coverage (SUMMARY)                       |
|                                                  |
| Bao gom TAT CA instances, failed = 0            |
| = (55.0 + 0 + 72.3 + 0 + 60.0) / 5            |
| = 187.3 / 5                                     |
| = 37.46                                         |
+--------------------------------------------------+

+--------------------------------------------------+
| full_av_pass_coverage (SUMMARY)                  |
|                                                  |
| CHI bao gom instances co test PASSED             |
| Loai bo cac gia tri == -1                        |
| = (55.0 + 72.3 + 60.0) / 3                     |
| = 187.3 / 3                                     |
| = 62.43                                         |
+--------------------------------------------------+
```

### Tom tat su khac biet:

```
+========================+==========================================+=========================================+
|                        | full_av_coverage                         | full_av_pass_coverage                   |
+========================+==========================================+=========================================+
| Per-instance value     | mean(coverage khi pass), default=0       | mean(coverage khi pass), default=-1     |
+------------------------+------------------------------------------+-----------------------------------------+
| Aggregation behavior   | 0 DUOC tinh vao average                  | -1 BI LOAI khoi average                 |
+------------------------+------------------------------------------+-----------------------------------------+
| Y nghia               | Coverage trung binh tren TAT CA instances| Coverage trung binh CHI tren instances  |
|                        | (failed instances dong gop 0%)           | co it nhat 1 test PASSED                |
+------------------------+------------------------------------------+-----------------------------------------+
| Khi nao khac nhau?    | Khi co instances ma TAT CA tests failed  | Khi co instances ma TAT CA tests failed |
+------------------------+------------------------------------------+-----------------------------------------+
| full_av_coverage       | <= full_av_pass_coverage (luon luon)      |                                         |
+========================+==========================================+=========================================+
```

---

## 4. Pass@k - Cach tinh

### Per-instance (`get_eval_report()` - line 331-341)

```python
# Vi du: tests_passed = [True, False, True, False, True]
#                         ^1     ^2     ^3     ^4     ^5

full_pass_at_1 = any([True])                    = True    # Sample 1 pass?
full_pass_at_5 = any([True, False, True, False, True]) = True    # Bat ky sample nao trong 5 pass?

full_avg_pass_at_1 = 1/1 = 1.0                           # Ti le pass trong 1 sample
full_avg_pass_at_5 = 3/5 = 0.6                           # Ti le pass trong 5 samples
```

### Aggregation across all instances

```
Instance 1: full_pass_at_1 = True  (1)
Instance 2: full_pass_at_1 = False (0)
Instance 3: full_pass_at_1 = True  (1)
Instance 4: full_pass_at_1 = False (0)
Instance 5: full_pass_at_1 = True  (1)

Summary full_pass_at_1 = (1+0+1+0+1) / 5 = 0.6 = 60%
```

**pass@1 = Ti le instances ma sample dau tien pass duoc tat ca tests**

---

## 5. FULL PIPELINE DIAGRAM

```
+=============================================================================+
|                        TESTGENEVAL PIPELINE                                 |
+=============================================================================+

[1] INFERENCE
    Model nhan: prompt + code context
    Model tra ve: k test suites (vd: k=1 cho full, k=5 cho completion)
    Output: predictions.jsonl
    {
      "id": "instance_id",
      "preds": {
        "full": ["import unittest\nclass TestFoo..."],     # 1 sample
        "first": ["def test_new():...","def test_new():..."],  # k samples
        "last":  ["def test_last():...","def test_last():..."],
        "extra": ["def test_extra():..."]
      }
    }
         |
         v
[2] DOCKER EVALUATION (per instance, per setting, per sample)
    +-----------------------------------------------------------+
    | Docker Container                                          |
    |                                                           |
    | a) Apply gold code patch (ma nguon goc)                   |
    | b) Apply/create test file tu prediction                   |
    | c) Run: coverage run -m pytest <test_file>                |
    |    |                                                      |
    |    +-> returncode == 0? ----YES---> Extract coverage %    |
    |    |                                 Extract mutation %   |
    |    +-> returncode != 0? ----NO----> coverage = -1         |
    |                                                           |
    | Output: eval.log file                                     |
    +-----------------------------------------------------------+

    Log format:
    >>>>> Tests config full pred
    TestsTime: 2.5
    >>>>> All Tests Passed        (hoac "Some Tests Failed")
    CoverageLOG: 67.5%           (chi khi passed)
    MutationLOG: 45.2%           (chi khi passed)
         |
         v
[3] LOG PARSING (get_logs_eval)
    Parse log -> Dict per setting:
    {
      "full": {
        "tests_passed":  [True, False, True],    # per sample
        "coverage":      [67.5, -1,    72.3],    # -1 = failed
        "mutation_score": [45.2, -1,   50.1],
        "test_time":     [2.5,  1.2,   3.1]
      }
    }
         |
         v
[4] PER-INSTANCE METRICS (get_eval_report + add_execution_metric)

    Coverage values: [67.5, -1, 72.3]
    Non-negative:    [67.5, 72.3]

    full_av_coverage      = mean(67.5, 72.3) = 69.9    (default 0 if empty)
    full_av_pass_coverage = mean(67.5, 72.3) = 69.9    (default -1 if empty)

    tests_passed: [True, False, True]
    full_pass_at_1 = any([True])  = True
    full_pass_at_3 = any([True, False, True]) = True
    full_avg_pass_at_1 = 1/1 = 1.0
    full_avg_pass_at_3 = 2/3 = 0.667
         |
         v
[5] AGGREGATION ACROSS ALL INSTANCES (get_model_eval_summary)

    Per metric, collect values from all instances:
    total_metrics["full_av_coverage"] = [69.9, 0, 45.2, 80.1, ...]
    total_metrics["full_av_pass_coverage"] = [69.9, -1, 45.2, 80.1, ...]

    Remove -1 values, then average:

    full_av_coverage:      mean(69.9, 0, 45.2, 80.1)   = 48.8  <-- 0 included!
    full_av_pass_coverage: mean(69.9, 45.2, 80.1)       = 65.1  <-- -1 excluded!
    full_pass_at_1:        mean(1, 0, 1, 1)              = 0.75  = 75%
```

---

## 6. Cho completion settings (first/last/extra) - Coverage Improvement

```
Completion settings khac "full" o cho: so sanh voi BASELINE

baseline_covs = {
    "first": 0,                 # Preamble only -> 0% coverage
    "last_minus_one": 45.2,     # All tests except last
    "last": 67.5                # All tests
}

EXECUTION_MAPPING = {
    "last": "last_minus_one",   # "last" setting so sanh voi "last_minus_one" baseline
    "extra": "last"             # "extra" setting so sanh voi "last" baseline
}
# "first" setting: baseline = 0 (boi vi chua co test nao)

Vi du cho setting "last":
    predicted_coverage = 52.0
    baseline_coverage  = 45.2    (tu baseline_covs["last_minus_one"])

    improvement = 52.0 - 45.2 = 6.8   (> 0, giu nguyen)

    last_av_coverage_imp_baseline = 6.8
    last_av_pass_coverage_imp_baseline = 6.8

    Neu improvement < 0:
    last_av_coverage_imp_baseline = 0      (clamp to 0)
    last_av_pass_coverage_imp_baseline = -1 (excluded from aggregation)
```

---

## 7. Summary: Tat ca metrics

```
+===========================+==========================================================+
| Metric                    | Y nghia                                                  |
+===========================+==========================================================+
| full_pass_at_1            | % instances co sample dau tien pass (binary)             |
| full_pass_at_5            | % instances co it nhat 1 trong 5 samples pass            |
| full_avg_pass_at_1        | Tuong tu pass_at_1 (vi chi 1 sample)                     |
| full_avg_pass_at_5        | Ti le samples pass trung binh trong 5 samples            |
+---------------------------+----------------------------------------------------------+
| full_av_coverage          | Coverage TB, instances failed dong gop 0%                |
| full_av_pass_coverage     | Coverage TB chi tinh instances co test passed            |
+---------------------------+----------------------------------------------------------+
| full_av_mutation_score    | Mutation score TB, instances failed dong gop 0%          |
| full_av_pass_mutation_score | Mutation score TB chi tinh instances passed             |
+---------------------------+----------------------------------------------------------+
| first_av_coverage_imp_baseline  | Coverage improvement so voi baseline (first)       |
| last_av_coverage_imp_baseline   | Coverage improvement so voi baseline (last)        |
| extra_av_coverage_imp_baseline  | Coverage improvement so voi baseline (extra)       |
+===========================+==========================================================+
```

---

## 8. Huong dan trich xuat pass@1 cho project khac

Neu project cua ban chi can **pass@1**, day la logic toi gian:

### Minimal pass@1 Implementation

```python
"""
Minimal pass@1 calculation - extract from testgeneval
"""
import subprocess
import json


def run_test_and_check_pass(test_file_path: str, timeout: int = 300) -> bool:
    """
    Chay pytest va kiem tra test co pass khong.

    Returns: True neu tat ca tests passed, False neu khong
    """
    try:
        result = subprocess.run(
            ["python", "-m", "pytest", test_file_path, "-x"],
            capture_output=True,
            text=True,
            timeout=timeout
        )
        return result.returncode == 0
    except subprocess.TimeoutExpired:
        return False


def calculate_pass_at_k(results: list[bool], k: int) -> bool:
    """
    Tinh pass@k cho 1 instance.

    Args:
        results: list cac ket qua True/False cho moi sample
        k: so samples xet
    Returns:
        True neu bat ky sample nao trong k samples dau tien pass
    """
    if len(results) < k:
        return None  # Khong du samples
    return any(results[:k])


def aggregate_pass_at_k(all_instance_results: dict[str, list[bool]], k: int) -> float:
    """
    Tinh pass@k tren tat ca instances.

    Args:
        all_instance_results: {instance_id: [True, False, ...]}
        k: so samples
    Returns:
        Ti le instances co it nhat 1 test passed trong k samples
    """
    pass_count = 0
    total = 0
    for instance_id, results in all_instance_results.items():
        pass_k = calculate_pass_at_k(results, k)
        if pass_k is not None:
            total += 1
            if pass_k:
                pass_count += 1

    return pass_count / total if total > 0 else 0


# === EXAMPLE USAGE ===
if __name__ == "__main__":
    # Gia su ban da chay tests va co ket qua:
    all_results = {
        "instance_1": [True],       # 1 sample, passed
        "instance_2": [False],      # 1 sample, failed
        "instance_3": [True],       # 1 sample, passed
        "instance_4": [False],      # 1 sample, failed
        "instance_5": [True],       # 1 sample, passed
    }

    pass_at_1 = aggregate_pass_at_k(all_results, k=1)
    print(f"pass@1 = {pass_at_1:.2%}")  # 60.00%
```

### Mapping voi TestGenEval code goc

```
TestGenEval Code                    ->  Minimal Code
===========================             ====================
context_manager.run_tests_task()    ->  run_test_and_check_pass()
  returncode == 0                   ->    result.returncode == 0

get_logs_eval()                     ->  (khong can - truc tiep dung bool)
  tests_passed list                 ->    results list

get_eval_report()                   ->  calculate_pass_at_k()
  any(tests_passed[:k])            ->    any(results[:k])

get_model_eval_summary()            ->  aggregate_pass_at_k()
  mean of all pass_at_k values     ->    pass_count / total
```

### Neu can coverage nua

```python
def run_test_with_coverage(
    test_file: str,
    code_file: str,
    timeout: int = 300
) -> tuple[bool, float]:
    """
    Chay test va lay coverage.

    Returns: (test_passed, coverage_percent)
        coverage_percent = -1 neu test failed
    """
    # Chay test voi coverage
    result = subprocess.run(
        ["python", "-m", "coverage", "run", "-m", "pytest", test_file, "-x"],
        capture_output=True, text=True, timeout=timeout
    )

    test_passed = result.returncode == 0

    if not test_passed:
        return False, -1.0

    # Export coverage data
    subprocess.run(["python", "-m", "coverage", "json", "-o", "coverage.json"])

    with open("coverage.json") as f:
        cov_data = json.load(f)

    if code_file in cov_data["files"]:
        coverage = cov_data["files"][code_file]["summary"]["percent_covered"]
    else:
        coverage = -1.0

    return True, coverage


def aggregate_coverage(
    all_coverages: dict[str, list[float]],
    include_failed_as_zero: bool = True
) -> float:
    """
    Tinh average coverage.

    include_failed_as_zero=True  -> full_av_coverage      (failed = 0, tinh vao)
    include_failed_as_zero=False -> full_av_pass_coverage  (failed = -1, loai bo)
    """
    values = []
    for instance_id, coverages in all_coverages.items():
        non_negative = [c for c in coverages if c >= 0]
        if len(non_negative) > 0:
            values.append(sum(non_negative) / len(non_negative))
        else:
            if include_failed_as_zero:
                values.append(0)    # Dong gop 0 vao trung binh
            # else: khong them gi (loai bo instance nay)

    return sum(values) / len(values) if values else 0
```
