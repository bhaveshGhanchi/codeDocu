# codeDocu

codeDocu is an experiment to generate docstrings for code from inside VS Code.

I built it to see how far a small fine-tuned model could go in explaining functions and writing documentation that a developer would actually keep.

![codeDocu architecture](docs/assets/architecture.svg)

## What is in this repo

- VS Code extension code for the "Generate Docstring for Code" command
- Fine-tuning notebook and experiments
- Model-hosting scripts used during development

## Status

This is an older experiment and not actively maintained. The README and demo GIF are being cleaned up so the idea is easier to understand.

## Why I built it

Documentation is often skipped because it breaks flow. I wanted to test whether generating a first draft inside the editor makes developers more likely to document code.
