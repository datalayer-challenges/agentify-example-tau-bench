# Agentify Example: Tau-Bench

Example code for agentifying Tau-Bench using A2A and MCP standards.

## Project Structure

```
src/
├── green_agent/    # Assessment manager agent
├── white_agent/    # Target agent being tested
└── launcher.py     # Evaluation coordinator
```

## Installation

```bash
uv sync
```

## Usage

First, configure `.env` with
```
AZURE_API_KEY = "..."
AZURE_API_BASE = "https://datalayer-openai-test.openai.azure.com"
AZURE_API_VERSION = "2023-12-01-preview"
```
then

```bash
# Launch complete evaluation
uv run python main.py launch
```
