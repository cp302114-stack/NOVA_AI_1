---
base_model: togethercomputer/gpt-oss-20b-bf16
library_name: peft
tags:
  - nova-ai
  - lora
  - ai-agent
  - research
  - coding-assistant
  - productivity
  - multilingual
---

# NOVA-1 — Personal Intelligence & Execution Agent

NOVA-1 is an experimental fine-tuned AI model adapter designed to support personal and professional assistant tasks.

Built on **GPT-OSS-20B BF16**, NOVA-1 focuses on structured instruction following, intent recognition, task planning, tool selection, research verification, coding assistance, communication, productivity, and safe action handling.

This repository contains the fine-tuned adapter, not the complete base model.

## Model Details

- **Developed by:** NOVA AI Project
- **Model type:** LoRA fine-tuned language model adapter
- **Base model:** togethercomputer/gpt-oss-20b-bf16
- **Architecture:** GPT-OSS-20B with PEFT adapter
- **Languages represented in project data:** English, Hindi, Spanish, French
- **Framework:** PEFT 0.15.1
- **Training method:** Supervised fine-tuning with LoRA

## Intended Uses

### Direct Use

NOVA-1 is designed for experimentation with structured assistant responses and multi-domain task planning.

### Downstream Use

Potential applications include:

- Educational research and scholarship discovery.
- Web research and source verification.
- Coding and technical assistance.
- Productivity and task management.
- Communication drafting.
- AI agents with tool selection and approval workflows.

Live information and external actions require separately connected tools and APIs.

### Out-of-Scope Uses

NOVA-1 should not be used as the sole source for medical, legal, financial, or other high-impact decisions. It should not independently perform irreversible actions or submit applications without human approval.

## Bias, Risks and Limitations

- Generated information may be incorrect or outdated.
- The model may not consistently follow every instruction.
- Multilingual data representation does not guarantee equal performance across languages.
- Real-time information requires external data sources.
- Tool execution requires a separately implemented backend.
- The underlying base model's limitations still apply.

### Recommendations

Verify important information using reliable and official sources. Require explicit user approval before sending messages, submitting applications, deleting files, installing software, or sharing personal information.

## How to Get Started

This repository contains a PEFT adapter. Obtain access to the base model and install compatible versions of PyTorch, Transformers and PEFT.

Example adapter-loading workflow:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base_model_id = "togethercomputer/gpt-oss-20b-bf16"
adapter_id = "YOUR_USERNAME/NOVA-1"

tokenizer = AutoTokenizer.from_pretrained(base_model_id)

base_model = AutoModelForCausalLM.from_pretrained(
    base_model_id,
    device_map="auto"
)

model = PeftModel.from_pretrained(
    base_model,
    adapter_id
)
```

Note: This is an illustrative loading workflow. Verify compatibility between the base model architecture, PEFT adapter and Transformers version before inference.

## Training Details

### Training Data

The project uses an instruction-completion dataset named `nova_agent_instructions`.

The dataset covers six major categories:

1. Intent recognition.
2. Research and verification.
3. Tool selection and task planning.
4. Coding assistance.
5. Communication and productivity.
6. Safety and permission handling.

Examples include educational opportunities, sports analytics, web research, software development and responsible task execution.

The dataset was expanded with additional domain-specific and general-purpose examples before the latest AutoScientist training run.

### Training Procedure

- **Training approach:** Supervised fine-tuning (SFT).
- **Fine-tuning method:** LoRA.
- **Training platform:** Adaption AutoScientist.
- **Training hardware:** NVIDIA H100 80GB GPU.
- **Evaluation hardware:** NVIDIA H100 80GB GPU.
- **Framework:** PEFT 0.15.1.

Exact hyperparameters and final dataset row count should be added when confirmed from the training run and exported configuration.

## Evaluation

The latest AutoScientist run reported:

- **Training status:** Success.
- **Reported gain:** +35.9%.

This is the platform-reported gain. The exact evaluation metric, baseline, sample size and evaluation rubric should be consulted before interpreting it as an accuracy or general capability improvement.

Separate dataset analysis found education and research signals carried from prompts into responses in 71.8% of eligible matches across five language cohorts. This measures theme retention, not factual accuracy.

## Technical Specifications

- **Base model:** GPT-OSS-20B BF16.
- **Fine-tuning:** LoRA adapter.
- **Adapter format:** Safetensors.
- **PEFT version:** 0.15.1.
- **Training infrastructure:** Cloud-based GPU training.

## Project Links

- **Project dashboard:** https://nova-1.adaptionlabs.app
- **Base model:** https://huggingface.co/togethercomputer/gpt-oss-20b-bf16

## License

The adapter's distribution terms and the base model's license must be reviewed before redistribution. Refer to the base model repository for its licensing terms.

## Model Card Authors

NOVA AI Project