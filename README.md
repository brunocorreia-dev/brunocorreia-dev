# <img src="assets/prompt.svg" width="28" height="24" alt=""> Bruno Correia

**Building intelligent systems.**<br>
Software Engineering Student & AI Systems Builder

## About

I study Software Engineering at UNINTER and focus on AI and machine learning engineering.
I build tools to explore how AI can help developers work with a codebase while keeping control of their data and decisions.

## Currently building — DocGen

I'm developing DocGen, a local-first AI assistant for software development.
Its CLI-first architecture lets you go from a request to a reviewed code change in the terminal.

**Working today**

- DocGen maps the repository and coordinates agents that plan, implement, and review changes.
- Models run locally through Ollama. Project memory keeps decisions and context on your machine across sessions.
- You approve the plan, then review each diff before DocGen writes it to your repository.

**Planned** — Evaluate plan and code quality with real models and add a CLI command to launch the web interface.

[Repository](https://github.com/brunocorreia-dev/docgen) · [Architecture](https://github.com/brunocorreia-dev/docgen/blob/main/docs/architecture/target-architecture.md) · [Roadmap](https://github.com/brunocorreia-dev/docgen/blob/main/docs/implementation/backend-roadmap.md)

## Selected project — ChurnLens

I built [ChurnLens](https://github.com/brunocorreia-dev/churnlens) to predict customer churn using IBM’s Telco Customer Churn dataset.
It’s an end-to-end ML learning project with no production deployment.

After exploring the data and comparing models through cross-validation, I chose logistic regression for its interpretability.
Training and the REST API share one scikit-learn pipeline for preprocessing and prediction.
Automated tests check that API predictions match the saved model, and Docker packages the API.

On the [held-out test set](https://github.com/brunocorreia-dev/churnlens/blob/main/models/metrics.json), the model scored **0.842 ROC-AUC**.
Tuning the decision threshold to **0.4009** for F1 raised recall to **0.682**, at the cost of lower precision.

## What I'm exploring

- AI and machine learning, from training pipelines to model serving
- Local models and how agents share context and coordinate tasks
- Software architecture, developer experience, and automation

## Engineering principles

- **Privacy by design** — Keep sensitive data local by default.
- **Human oversight** — Show the proposed change and ask before applying it.
- **Reproducibility** — Record the data split, model settings, and evaluation steps.
- **Clear documentation** — Explain how to run a project and where its limits are.

*Learning by building. Building with purpose.*
