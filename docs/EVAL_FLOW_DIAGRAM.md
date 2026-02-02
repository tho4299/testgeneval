# TestGenEval - Evaluation Flow Diagram

## Tổng Quan Kiến Trúc

Project TestGenEval đánh giá khả năng sinh test của các LLM thông qua 4 giai đoạn chính:

```mermaid
flowchart TB
    subgraph Phase1["📊 Phase 1: Dataset Preparation"]
        A1[HuggingFace Dataset<br/>hoặc Local JSONL] --> A2[Load Dataset]
        A2 --> A3[Add Prompts via<br/>InstructPrompt/Llama3Prompt/etc]
        A3 --> A4["Dataset với preds_prompts<br/>(full, first, last, extra)"]
    end

    subgraph Phase2["🤖 Phase 2: Model Inference"]
        B1{Model Type?}
        B1 -->|API| B2[OpenAI / Claude / Llama405B<br/>run_api.py]
        B1 -->|Local| B3[HuggingFace + vLLM<br/>run_huggingface.py]
        B2 --> B4[predictions.jsonl]
        B3 --> B4
    end

    subgraph Phase3["🐳 Phase 3: Docker Evaluation"]
        C1[Load Predictions] --> C2[Create Task Instances]
        C2 --> C3[Launch Docker Containers<br/>run_docker.py]
        C3 --> C4[evaluate_instance.py<br/>trong Container]
        C4 --> C5[Run Tests + Coverage<br/>+ Mutation Testing]
        C5 --> C6[evaluation_logs/*.eval.log]
    end

    subgraph Phase4["📈 Phase 4: Report Generation"]
        D1[Parse Logs] --> D2[Aggregate Metrics]
        D2 --> D3[Generate Reports<br/>JSON + Summary]
    end

    Phase1 --> Phase2
    Phase2 --> Phase3
    Phase3 --> Phase4
```

## Chi Tiết Từng Giai Đoạn

### 1. Dataset Preparation

```mermaid
flowchart LR
    subgraph Input["Input Dataset"]
        I1[code_src: source code]
        I2[code_file: filename]
        I3[preds_context: test structure]
        I4[test_patch: gold test]
    end

    subgraph PromptConfig["Prompt Configuration"]
        P1[InstructPrompt]
        P2[Llama3Prompt]
        P3[Gemma2Prompt]
        P4[CodestralPrompt]
    end

    subgraph Output["Output: 4 Settings"]
        O1["full: sinh toàn bộ test file"]
        O2["first: hoàn thành sau preamble"]
        O3["last: hoàn thành sau test cuối-1"]
        O4["extra: thêm test sau test cuối"]
    end

    Input --> PromptConfig
    PromptConfig --> Output
```

### 2. Model Inference

```mermaid
flowchart TB
    subgraph APIModels["API Models (run_api.py)"]
        A1[OpenAI<br/>gpt-4o, gpt-4, gpt-3.5]
        A2[Anthropic Claude<br/>claude-3.5-sonnet]
        A3[Llama 3.1 405B<br/>via Together API]
    end

    subgraph HFModels["HuggingFace Models (run_huggingface.py)"]
        H1[Meta-Llama 3/3.1<br/>8B, 70B]
        H2[CodeLlama<br/>7B, 70B]
        H3[DeepSeek-Coder]
        H4[Mistral Codestral]
        H5[Google Gemma 2]
    end

    subgraph Features["Inference Features"]
        F1[Token limit management]
        F2[Prompt truncation]
        F3[Retry với exponential backoff]
        F4[Cost tracking]
        F5[vLLM batch inference]
        F6[Tensor parallelism]
    end

    APIModels --> Features
    HFModels --> Features
    Features --> OUT[predictions.jsonl]
```

### 3. Docker Evaluation Pipeline

```mermaid
flowchart TB
    subgraph DockerSetup["Docker Container Setup"]
        D1["Select Image:<br/>swe-bench-{repo}-testbed:{version}"]
        D2["Mount Volumes:<br/>logs, swebench_docker"]
        D3["Pass ENV:<br/>SETTING, TIMEOUT, etc."]
    end

    subgraph Execution["evaluate_instance.py"]
        E1["1. Extract Test Structure<br/>(preamble, classes, functions)"]
        E2["2. Setup Repository<br/>checkout base_commit"]
        E3["3. Install Dependencies<br/>version-specific"]
        E4["4. Create Test File<br/>insert predicted test"]
        E5["5. Run Tests<br/>coverage run pytest"]
        E6["6. Mutation Testing<br/>cosmic-ray (full only)"]
        E7["7. Extract Metrics<br/>& Log Results"]
    end

    subgraph Metrics["Output Metrics"]
        M1[tests_passed]
        M2[tests_compiled]
        M3[coverage %]
        M4[mutation_score %]
        M5[test_time]
    end

    DockerSetup --> Execution
    E1 --> E2 --> E3 --> E4 --> E5 --> E6 --> E7
    Execution --> Metrics
```

### 4. Report Generation

```mermaid
flowchart LR
    subgraph Input["evaluation_logs/"]
        L1["*.eval.log files"]
    end

    subgraph Processing["generate_report.py"]
        P1[Parse logs]
        P2[Extract metrics]
        P3[Aggregate by setting]
        P4[Calculate statistics]
    end

    subgraph Output["Output Reports"]
        O1["{model}_full.json<br/>Raw metrics"]
        O2["{model}_summary.json<br/>Aggregated stats"]
        O3["{model}_report.json<br/>Detailed breakdown"]
    end

    Input --> Processing --> Output
```

## Luồng Dữ Liệu Chi Tiết

```mermaid
sequenceDiagram
    participant U as User
    participant P as run_pipeline.py
    participant I as Inference<br/>(API/HF)
    participant E as run_evaluation.py
    participant D as Docker Container
    participant R as generate_report.py

    U->>P: python run_pipeline.py --model gpt-4o

    rect rgb(200, 220, 240)
        Note over P: Phase 1: Dataset Prep
        P->>P: Load dataset from HuggingFace
        P->>P: Add prompts (full/first/last/extra)
    end

    rect rgb(220, 240, 200)
        Note over P,I: Phase 2: Inference
        P->>I: Run inference với prompts
        I->>I: Generate predictions
        I->>P: Return predictions.jsonl
    end

    rect rgb(240, 220, 200)
        Note over P,D: Phase 3: Evaluation
        P->>E: Run evaluation
        loop For each prediction
            E->>D: Launch Docker container
            D->>D: Setup repo & install deps
            D->>D: Insert predicted test
            D->>D: Run pytest with coverage
            D->>D: Run mutation testing
            D->>E: Return eval.log
        end
    end

    rect rgb(240, 200, 240)
        Note over P,R: Phase 4: Reporting
        P->>R: Generate reports
        R->>R: Parse all logs
        R->>R: Aggregate metrics
        R->>U: Output JSON reports
    end
```

## Cấu Trúc Docker

```mermaid
graph TB
    subgraph BaseImage["Base Image (Dockerfile)"]
        B1[debian:bookworm-slim]
        B2[Python 3.11]
        B3[Miniconda]
        B4[Build tools]
    end

    subgraph RepoImages["Repository Images"]
        R1[django__django]
        R2[scikit-learn__scikit-learn]
        R3[pallets__flask]
        R4[pytest-dev__pytest]
        R5[... 18 repos total]
    end

    subgraph Versions["Version-specific"]
        V1[django:4.2]
        V2[django:5.0]
        V3[sklearn:1.3]
        V4[flask:2.0]
    end

    BaseImage --> RepoImages
    RepoImages --> Versions
```

## Key Metrics

| Metric | Setting | Mô tả |
|--------|---------|-------|
| `pass@1` | full | Test pass với 1 sample |
| `pass@5` | first/last/extra | Test pass với 5 samples |
| `coverage` | all | % code coverage |
| `mutation_score` | full | % mutations killed |
| `test_time` | all | Thời gian chạy test |

## Entry Points

```
run_pipeline.py          # Master orchestrator - chạy toàn bộ pipeline
├── inference/api/run_api.py           # API inference (OpenAI/Claude)
├── inference/huggingface/run_huggingface.py  # Local inference (vLLM)
├── run_evaluation.py                  # Standalone evaluation
└── generate_report.py                 # Report generation

swebench_docker/
├── run_docker.py        # Launch Docker containers
├── evaluate_instance.py # Evaluation logic trong container
├── context_manager.py   # Environment management
└── constants.py         # Repo/version configurations
```

## Ví Dụ Chạy Pipeline

```bash
# Full pipeline với GPT-4o
python run_pipeline.py \
    --model gpt-4o \
    --temperature 0.2 \
    --output_dir ./results \
    --num_processes 8

# Chỉ chạy evaluation với predictions có sẵn
python run_evaluation.py \
    --predictions_path ./predictions.jsonl \
    --output_dir ./eval_logs \
    --num_processes 4

# Generate reports từ logs
python generate_report.py \
    --log_dir ./eval_logs \
    --output_dir ./reports
```
