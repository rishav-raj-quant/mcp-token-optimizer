# TokenForge — Prompt and Context Utilities

TokenForge is a Python package with text-processing helpers, a FastAPI dashboard and an MCP server. It is intended for testing ways to shorten or restructure prompts and context before sending them to a language model.

## Included modules

The `token_forge/optimizers/` directory contains 13 modules covering:

- Token-boundary padding experiments.
- Chat-history and log condensation.
- Code and structured-data minification.
- Lexical context selection and Jaccard-based query caching.
- Keyword-based model-tier recommendations.
- Optional system-prompt section removal.
- Stopword removal and tool-list pruning.

The MCP server currently exposes 9 tools. The dashboard provides a separate HTTP interface for selected optimizers.

## Install

From the repository root:

```bash
python -m venv .venv
# Activate the environment, then:
pip install -e .
```

The package installs two commands:

```bash
tokenforge-mcp
tokenforge-dashboard
```

## Run the dashboard

```bash
tokenforge-dashboard
```

The dashboard starts locally on `http://127.0.0.1:8000`. It uses tiktoken to estimate token counts for selected encodings. These estimates may differ from a provider's actual tokenizer and billing rules.

## How the optimizers work

- The semantic compressor scores lines using lexical features; it does not understand meaning the way an embedding model does.
- The semantic cache compares unique word sets with Jaccard similarity. A cache hit can return an earlier response to a similar-looking query, so review the threshold and use case carefully.
- The model router uses keyword and prompt-length rules to recommend a model tier. It does not call or switch models.
- The tool pruner uses keyword matching against tool names and descriptions.
- The cache aligner adds padding to reach a token-count boundary. This does not guarantee a provider prompt-cache hit and may increase prompt size.

These utilities can remove important context or change the meaning of a prompt. Review optimized output before using it in an application.

## Tests

The repository currently contains a small pytest suite covering selected optimizers:

```bash
pytest
```

The tests do not provide 100% coverage of all modules. No verified 42.6% token reduction, 100% cache savings or provider-billing reduction is claimed. Measure each use case with the target model and real tokenizer before estimating savings.

This is a local developer utility, not a universal token-optimization service.
