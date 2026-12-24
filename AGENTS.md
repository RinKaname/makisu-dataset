# AGENTS.md — RinKaname/makisu-dataset

> Migrated from Google Jules memories for Google Antigravity.

## Workflow & Preferences

- Before making code changes, enter deep planning mode: ask clarifying questions to confirm assumptions and requirements (avoiding questions whose answers can be derived directly from the codebase). Create an execution plan only after requirements are clear; once approved, execute autonomously without asking for further confirmation unless blocked.

## Build, Run & Test

- The user approves of an iterative workflow for large dataset creation, specifically using temporary Python scripts to generate and append data in batches to avoid context or output limitations.

## Architecture & Project Notes

- The user values interdisciplinary content that bridges a persona's canonical background (e.g., Physics) with the specific dataset domain (e.g., AI or Finance) using advanced, niche concepts (e.g., Riemann-Theta Boltzmann Machines).
- For fine-tuning tasks, the user targets a dataset size of approximately 1000 entries to ensure sufficient depth and variety.
- For domain-specific dataset expansion, the user frequently provides bulk lists of specific questions (e.g., numbered lists of technical queries) and tasks the agent with parsing them and drafting the corresponding persona-aligned assistant responses.
- The user appreciates the inclusion of specific 'easter egg' or meme-based interactions within persona datasets (e.g., character comparisons/jokes) to add flavor.
- For fine-tuning datasets, the user values a balanced distribution between high-level domain-specific knowledge (e.g., Quantitative Finance) and synthetic persona-driven interactions (e.g., lore, general chat) to ensure character realism.
- When generating technical or domain-specific content (e.g., Finance, Math) within a persona-based dataset, the user mandates 100% technical accuracy while maintaining the character's tone.
- Datasets created for this project require a JSON object schema with specific keys: system, user, and assistant.
- When creating persona-based datasets, the user prefers the assistant to maintain a professional identity during interactions and only apply the requested persona to the generated content (e.g., the assistant column).
- The user prefers datasets to be generated in JSONL format, specifically for fine-tuning Qwen models.
- The repository contains an agents.md file that defines agent personas (e.g., Makise Kurisu) used for creating synthetic datasets.
