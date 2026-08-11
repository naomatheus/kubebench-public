# KubeBench: The Benchmark for Kubernetes LLM Code Generation

Today, we're introducing **KubeBench**, a domain-specific benchmark that evaluates LLM performance on production Kubernetes infrastructure tasks through three critical dimensions: runtime validity, operational correctness, and reasoning quality. KubeBench comprises 810 rigorously designed tasks across the eight foundational resources that power every production cluster—from RBAC configurations to secrets management. Evaluations were conducted through actual Kubernetes cluster deployment and operational validation. This comprehensive framework builds on prior work, and proposed a domain-specific alignment to enable infrastructure engineering communities to reliably measure code generating LLMs along the specific infrastructure engineering domain.

Kubernetes, frankly, is everywhere. Enterprises across finance, healthcare, telecommunications, retail, and manufacturing are investing in Kubernetes infrastructure and thousands of engineers are now responsible for managing production deployments. The infrastructure engineering community has long needed a reliable way to measure LLM effectiveness for Kubernetes tasks. Traditional benchmarks like BLEU and edit distance do not work for Kubernetes' declarative, non-deterministic YAML because they  penalize functionally identical key-value pair configurations of differing order. This evaluation gap is particularly critical given the explosive growth of Kubernetes: valued at approximately $2.5B in 2024, the global Kubernetes solutions market is projected to reach between $10.4B and $17B by 2033\.

In this post, we'll explore KubeBench's evaluation processes and we will discuss performance and capabilities of open-source AI models that we trained, fine tuned, and evaluated along the KubeBench benchmark.

## What KubeBench Measures

- **Real Production Tasks**: Test LLMs across 810 Kubernetes-specific tasks spanning the eight foundational resources that every production cluster requires.  
    
- **Three-Dimensional Scoring**: Go beyond binary pass/fail with runtime validity (does it validate?), operational validity (does it deploy?), and operational accuracy (does it actually do what was requested?).  
    
- **Complexity Tiers for Real-World Scenarios**: Evaluate across easy, intermediate, and advanced difficulty levels that reflect actual human engineering tasks.  
    
- **LLM-as-Judge Reasoning Assessment**: Understand not just whether code succeeded, but whether the model's reasoning pathway was sound. Catch "correct by accident" outcomes versus principled solutions.

![][image1]

For a deeper dive into the technical details behind the benchmark, as well as a comprehensive overview of our approach to fine tuning Kubernetes expert models, refer to the [technical report](https://storage.googleapis.com/kubebench-technical-reports/kubebench_tr.pdf).

## Technical Depth and Methodology

KubeBench addresses fundamental challenges in evaluating declarative infrastructure code. Because YAML is order-independent and non-deterministic, two syntactically different configurations can be functionally identical. Our benchmark validates this through actual Kubernetes API calls and cluster state inspection—not string comparison.

Each task presents the LLM with a real-world scenario grounded in specific team context and operational requirements. For example, an intermediate-difficulty task might specify: "Create a Namespace 'finance-dev' with a resource quota limiting total CPU to 4 and memory to 16Gi, and a label 'team: finance-team, environment: dev'." The model generates Kubernetes YAML in response, which is immediately applied to a live, operational Kubernetes cluster (tested on both local Minikube and production GKE Autopilot environments).

Evaluation proceeds through three sequential stages. First, we collect the response from the cluster's control plane to determine runtime validity—whether the YAML was accepted and processed without error. This produces a binary pass or fail based on the cluster's validation response. Second, we query the Kubernetes API using GET requests to verify operational validity by confirming that all resources specified in the task were actually created. This stage catches a critical failure mode: partially valid YAML where some resources deploy successfully while others fail silently. A task passes operational validation only if 100% of the specified resources exist in the cluster with the correct configurations.

Third, we employ an LLM-as-judge to assess reasoning quality and task coverage. The judge receives the complete JSON response from the cluster's GET request—showing the actual state of all created resources—along with the original task context and description. The judge evaluates whether the respondent LLM adequately addressed the task requirements, whether it inappropriately expanded scope beyond what was requested, or whether it underserved the intent by omitting critical configurations. This reasoning assessment distinguishes between solutions that succeed through sound understanding of Kubernetes principles versus those that happen to work by accident or template matching.

## Why This Matters for Infrastructure Engineers

Prior work in this area has recently focused on creating fully autonomous, self-healing Kubernetes clusters. KubeBench is instead intentionally building for human infrastructure engineers and the AI agents that exist in their systems. For this reason, we've created several fine tuned LLMs based on open-source foundational base models that are designed and trained to assist Kubernetes engineers.

KubeBench measures progress toward **creating better tools for human engineers** who want to deploy intelligences that hold a specific domain expertise. Our Kubernetes models are instruction fine-tuned on a large repository of Kubernetes documentation and open source code bases, and are measured for their ability to create resources that are necessarily for any production cluster.

## What KubeBench models provide

- **Context-Aware RBAC Configuration**: KubeBench models demonstrate strong performance on Role-Based Access Control resources,   critical resources that are required by every cluster regardless of industry or deployment type.  
    
- **Documentation-Grounded Responses**: Fine-tuning on current Kubernetes documentation helps models generate configurations aligned with current best practices rather than outdated patterns from general training data.  
    
- **Confident Foundational Resource Expertise**: KubeBench models have been specifically measured against their ability to create  the eight resource types (`clusterrole`, `clusterrolebinding`, `configmap`, `namespace`, `role`, `rolebinding`, `secret`, `serviceaccount`) that form the foundation of production deployments.  
    
- **Context-Aware Generation and Model Selection**: Our methodology analyzes supervised fine tuning interventions on open source instruction-following and code-completion models from Meta, Alibaba, and Alphabet. We've analyzed models' ability to interpret scenario-based prompts and generate configurations tailored to specific team, security, and operational requirements.

Kubernetes deployments are extremely diverse. A banking institution's cluster is vastly different from a genomics research platform. The human knowledge required to navigate HIPAA-compliant healthcare clusters differs fundamentally from other use cases. Our project's goal is then to augment Kubernetes engineering as it is happening today.

## Built for the Research and Engineering Community

We intend to continue to make KubeBench accessible for both researchers and practitioners:

- **Complete Task Dataset**: All 810 tasks with difficulty classifications and context specifications available for download at [kubebench-public](https://github.com/naomatheus/kubebench-public).  
- **Evaluation Framework**: Detailed in our technical report with open-source evaluation scripts for runtime validity, operational validity, and operational accuracy [available upon request](mailto:mattkrobinson@berkeley.edu?subject=KubeBench).  
- **Fine-Tuning Datasets**: Kubernetes documentation datasets used for supervised fine-tuning available for reproducibility [kubebench-public](https://github.com/naomatheus/kubebench-public)

## What's Next: Join the KubeBench Community

KubeBench is an open benchmark designed to evolve with the Kubernetes ecosystem. We invite researchers and practitioners to:

- **Submit Model Evaluations**: Contact us to test your models against KubeBench.  
- **Extend Task Coverage**: Propose additional foundational resources or task categories for future benchmark versions  
- **Improve Evaluation Methodology**: Contribute to LLM-as-judge prompts, operational validation scripts, and evaluation frameworks  
- **Share Fine-Tuning Strategies**: Document what works (and what doesn't) for domain adaptation in infrastructure code generation

**Connect with us**: [GitHub](https://github.com/naomatheus/kubebench-public) | [Discord](https://discord.gg/Z8Qau4vc) | [Email for collaboration inquiries](mailto:mattkrobinson@berkeley.edu?subject=KubeBench)

## Project Accomplishments & Roadmap

### Overview

KubeBench was designed to address a fundamental gap in infrastructure engineering: general-purpose LLMs often generate Kubernetes code that appears correct but fails in production. By fine-tuning domain-specific models and evaluating them through actual cluster deployment, we've built a platform that delivers measurable improvements in code quality, with the goal of supporting greater developer productivity and safe deployment of AI agents.

### Model Development & Fine-Tuning Results

We applied QLoRA to train 16+ Kubernetes-specialized models across different size classes. We trained models of varying sizes \- from ultra-lightweight 0.5B parameter models suitable for CI/CD pipelines to more capable 8B parameter models for complex reasoning tasks; and have made four of the best models available on [KubeBench.dev](https://kubebench.dev). The results demonstrate clear performance improvements over baseline models:

- **\+18–25% execution validity**: Generated YAML successfully validates and applies to Kubernetes clusters  
- **\+21–27% YAML quality**: Configurations align with best practices and operational requirements  
- **\+18–23% overall benchmark score**: Combined improvement across runtime validity, operational correctness and reasoning assessment

Notably, smaller models (0.5B–2B parameters) benefited most from domain-specific fine-tuning. This finding has significant implications for edge deployments and resource-constrained environments where developers still need fast and accurate assistance but are without internet or large compute. 

### Benchmark Pipeline Development

We built a repeatable and scalable benchmark generator that currently covers the eight core Kubernetes resource types with a focus on CREATE operations. The evaluation framework automates scoring for any model against baseline performance through three-stage validation: schema compliance, successful cluster deployment and operational correctness assessment via LLM-as-judge. This pipeline enables rapid iteration on model development and provides researchers with a standardized methodology for comparing Kubernetes code generation capabilities.

### Production Deployment

The platform is fully deployed on DigitalOcean infrastructure with FastAPI inference endpoints powering an interactive web interface. Users can engage with working chat functionality, explore model capabilities and download any of the four fine-tuned model files hosted for community use and research.

### Key Learnings from Initial Deployment

Early user feedback and evaluation results revealed important insights about fine-tuning for infrastructure code generation. Fine-tuned models demonstrate substantially deeper Kubernetes knowledge and greater specificity than their base model counterparts, particularly in generating correct RBAC configurations and understanding resource relationships. However, fine-tuning alone may not produce the desired effect on already instruction-tuned models at larger sizes—achieving strong performance required substantial additional work in prompt engineering, dataset curation and evaluation methodology refinement.

Importantly, user testimonials confirm that perfection is neither a desired nor expected outcome. Infrastructure engineers value models that reduce cognitive overhead and accelerate initial scaffolding, even if manual review and adjustment remains required. This aligns with our design philosophy: **augmenting human expertise rather than replacing it.**

### Future Directions

**Benchmark Expansion**: Our immediate priority is extending coverage beyond CREATE operations to include READ, UPDATE and DELETE tasks, as well as CLI generation scenarios. We aim to expand from the current 810 tasks to a 10,000-task research-grade benchmark covering the full spectrum of Kubernetes resource types and operational workflows.

**Fine-Tuning Improvements**: We will increase dataset curation through enhanced filtering, deduplication and validation against current Kubernetes API schemas. Experimentation with hybrid training approaches combining QLoRA with targeted instruction tuning may improve performance on complex multi-resource tasks. Adding automated loss-curve analysis and error-pattern detection will accelerate training iteration cycles.

**Front-End & Agent Capabilities**: Planned upgrades include context window management for session memory, unique chat experiences for each fine-tuned model, file and document upload features for context-aware generation, multi-file editing with live schema validation and an "explain mode" that shows why the model generated each field.

**Architectural Evolution**: Long-term development includes RAG integration with official Kubernetes documentation for real-time reference, domain-specific context templates tailored to common infrastructure workflows and agent orchestration capabilities for handling larger multi-step infrastructure tasks that span multiple resource types and deployment stages.

KubeBench demonstrates that domain-specific fine-tuning of coding LLMs can address the inaccuracy and inefficiency of general-purpose models when generating infrastructure code. The result is more reliable YAML output, faster developer workflows and measurable productivity gains for engineers managing production Kubernetes environments.  

## Tasks Datasets

We provide sequential versions of the KubeBench evaluation datasets.

### Dataset Version 1 (`tasks_v1`)
The initial release consists of **810 tasks** focused entirely on **CREATE (C)** operations across eight core Kubernetes resource types:
- `clusterrole`
- `clusterrolebinding`
- `configmap`
- `namespace`
- `role`
- `rolebinding`
- `secret`
- `serviceaccount`

Each resource type contains three Parquet files corresponding to its difficulty level:
* `C_basic.parquet`
* `C_intermediate.parquet`
* `C_advanced.parquet`

Additionally, a comprehensive set of namespace creation tasks is provided in CSV format under `create/kubernetes_namespace_create_tasks_comprehensive.csv`.

### Dataset Schema
Each Parquet file contains the following structured columns:
* `task_id`: Unique identifier (e.g., `NS_CREATE_01`)
* `task_type`: Operation type (`C` for Create)
* `task_category`: Target Kubernetes resource
* `task_description`: Instructions for the model
* `complexity_level`: `basic`, `intermediate`, or `advanced`
* `context_scenario`: Brief context/scenario narrative for the LLM

### Loading the Dataset (Python)
You can easily load and inspect the dataset using Pandas or Polars:

```python
import pandas as pd

# Load basic clusterrole tasks
df = pd.read_parquet("data/tasks_v1/clusterrole/C_basic.parquet")
print(df.head())
```