
# QueryCraft AI
### Domain-Specific SQL Generation using LoRA Fine-Tuning

QueryCraft AI is a domain-specific AI project that fine-tunes
an open-source Large Language Model (LLM) to generate SQL queries
from natural-language questions and database schemas.

## Project Overview

The project uses Qwen2.5-1.5B-Instruct as its base model and
Parameter-Efficient Fine-Tuning (PEFT) with LoRA to adapt the
model for SQL generation.

## Technology Stack

- Python
- Google Colab
- Hugging Face Transformers
- Hugging Face TRL
- PEFT (LoRA)
- PyTorch
- Matplotlib
- SQL

## Base Model

Qwen/Qwen2.5-1.5B-Instruct

## Dataset

Dataset: b-mc2/sql-create-context

- Training examples: 450
- Evaluation examples: 50
- Task: Natural-language-to-SQL generation

Each example contains a database schema, a natural-language
question, and its corresponding SQL query.

## Fine-Tuning Configuration

| Parameter | Value |
|---|---|
| Method | LoRA |
| Rank (r) | 8 |
| LoRA Alpha | 16 |
| LoRA Dropout | 0.05 |
| Epochs | 3 |
| Learning Rate | 0.0002 |
| Batch Size | 1 |
| Gradient Accumulation | 8 |
| Maximum Sequence Length | 1024 |
| Optimizer | AdamW |

## Training Results

| Metric | Result |
|---|---:|
| Training Loss | 0.69125 |
| Final Validation Loss | 0.72195 |
| Training Steps | 168 |
| Training Examples | 450 |
| Evaluation Examples | 50 |

## Before-and-After Comparison

Three manually inspected test prompts were used.

| Task | Base Model | Fine-Tuned Model |
|---|---|---|
| Find top 3 highest-paid employees | Correct | Correct |
| Count customers in each city | Correct | Correct |
| Calculate total revenue | Correct | Correct |

The fine-tuned model generated concise SQL queries for
all three comparison prompts.

Both models answered all three prompts correctly.
This small comparison does not establish a general
accuracy improvement.

## Example

**Question:**

Find the top 3 highest-paid employees.

**Fine-Tuned Model Output:**

```sql
SELECT employee_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

## Project Files

- querycraft-lora/ - Saved LoRA adapter
- training_loss.png - Training and validation loss graph
- before_after_comparison.json - Model comparison results
- evaluation_report.json - Evaluation summary

## How to Use the Fine-Tuned Adapter

Install the required packages:

```bash
pip install torch transformers peft accelerate
```

Load the base model and adapter:

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM
from peft import PeftModel

BASE_MODEL = "Qwen/Qwen2.5-1.5B-Instruct"
ADAPTER_PATH = "./querycraft-lora"

tokenizer = AutoTokenizer.from_pretrained(ADAPTER_PATH)

base_model = AutoModelForCausalLM.from_pretrained(
    BASE_MODEL,
    torch_dtype=torch.float16,
    device_map="auto"
)

model = PeftModel.from_pretrained(
    base_model,
    ADAPTER_PATH
)

model.eval()
```

## Future Improvements

- Increase the size and diversity of the SQL dataset.
- Evaluate on a larger independent test set.
- Measure exact-match SQL accuracy.
- Test generated SQL against real databases.
- Improve performance on complex SQL queries.
- Deploy the model through an interactive web application.

## Conclusion

QueryCraft AI demonstrates domain-specific LLM fine-tuning
using LoRA. The project adapts Qwen2.5-1.5B-Instruct for
natural-language-to-SQL generation while saving the
fine-tuned adapter separately from the base model.
