# AI Tutorial

This repository contains a hands-on Python tutorial for learning modern AI workflows, including embeddings, retrieval-augmented generation (RAG), prompt engineering, and agent-based applications.

## Repository Structure

- `main.py` - A minimal Python entry point that prints a greeting.
- `pyproject.toml` - Project metadata and Python compatibility settings.
- `CH-1-LLMS/` - Notebook examples for embeddings and API calls.
  - `2_Embeddings.ipynb`
  - `APi_Calls.ipynb`
- `CH-2-RAG/` - Retrieval-augmented generation examples.
  - `1_RAG.ipynb`
  - `NovaS.pdf`
  - `chroma_db/` - Local Chroma database files for RAG experiments.
- `CH-3-Prompts/` - Prompt engineering and prompt design examples.
  - `Prompting_Types.ipynb`
- `CH-4-Agents/` - Agent workflows with tool binding, ReAct agents, structured output, RAG agents, and memory.
  - `1_Tool_Binding.ipynb`
  - `2_ReaAct_Agent.ipynb`
  - `3_Structured_output.ipynb`
  - `4_Prompt_tempelate.ipynb`
  - `5.1_RAG_semantic.ipynb`
  - `5.2_RAG_Agent.ipynb`
  - `6_Agent_Memory.ipynb`
  - `chroma_db_semantic/` - Local semantic vector store files.

## What This Tutorial Covers

- Embeddings and vector search
- API integration with modern LLM providers
- Retrieval-augmented generation (RAG)
- Prompt engineering techniques
- Agent-based AI workflows with tool invocation
- Memory-aware agents and knowledge retrieval

## Getting Started

1. Install Python 3.9 or newer.
2. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Install the packages you need for the notebooks. This repository does not currently include a pinned dependency list, so install the libraries used in the notebooks such as:

```bash
pip install langchain langchain-google-genai langchain-community python-dotenv
```

4. Load environment variables from `.env` before running notebooks that require API credentials.

## Running the Project

- To run the simple Python entry point:

```bash
python main.py
```

- To run the notebooks, open them in Jupyter or VS Code and execute cells interactively.


