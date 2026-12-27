# Agentic AI — Learning Notes & Experiments

A personal learning fork for exploring agentic AI through hands-on notebooks, small workflows, and practical examples.

This repository is forked from [Alireza-Akhavan/Agentic_AI](https://github.com/Alireza-Akhavan/Agentic_AI). I use it to study the course material, run examples, and practice building agents. The original course content belongs to its respective authors; this fork is a learning workspace.

## Topics & Learning Path

Follow the numbered notebooks in order within each topic. Some examples include Persian prompts and learning material.

| Notebook prefix | Topic | Starting point |
| --- | --- | --- |
| `00_` | OpenAI API basics and environment variables | [API tutorial](00_01_openai_api_tutorial.ipynb) |
| `02_` | Reflection workflows for visual, SQL, and essay generation | [Reflection workflow](02_01_reflection_visual_generation.ipynb) |
| `03_` | Tool use, function calling, and agent workflows | [Turning functions into tools](03_01_turning_functions_into_tools.ipynb) |
| `04_` | Model Context Protocol (MCP): clients, servers, tools, prompts, and resources | [Creating an MCP server](04_02_Creating_an_MCP_Server.ipynb) |
| `05_` | Component-level evaluation | [Evaluation notebook](05_01_Component-level_eval.ipynb) |
| `06_` | Customer service pipelines and multi-agent workflows | [Customer service pipeline](06_01_Customer_Service_Pipeline.ipynb) |
| `07_` | CrewAI examples, including research and customer support | [Research workflow with Ollama](07_01_crewai_research_write_article_Ollama.ipynb) |
| `08_` | LangChain and LangGraph: messages, memory, state, RAG, and evaluation | [Models, messages, and structured output](08_01-Models_Messages_StructuredOutput.ipynb) |

For retrieval-augmented generation, explore [embeddings](08_12-RAG_Embedding.ipynb), [Persian RAG](08_13-RAG_OpenAI_Persian.ipynb), and [RAG from PDF](08_14-RAG_from_PDF.ipynb).

## Repository Layout

```text
Agentic_AI/
├── *.ipynb             # Numbered lessons, examples, and exercises
├── mcp_project/        # MCP chatbot and research server example
├── mcp_project_full/   # Extended MCP example and paper metadata
├── utils/              # Helpers used by the notebooks
├── data/               # Sample CSV and SQLite data
├── instructions/       # Example workflow instructions
├── images/             # Diagrams and supporting images
└── sample_doc.pdf      # Sample document
```

## Getting Started

### 1. Clone this fork

```bash
git clone https://github.com/ImanGandomi/Agentic_AI.git
cd Agentic_AI
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

### 2. Install a starting environment

For the introductory OpenAI API notebooks:

```bash
python -m pip install jupyterlab openai python-dotenv
```

There is no shared dependency manifest in the current repository. Later notebooks require additional packages, such as Transformers, CrewAI, LangChain, LangGraph, or MCP. Check each notebook's imports and installation cells before running it.

Some examples use different library versions. Separate environments for different lesson groups can help keep their dependencies consistent.

### 3. Configure the selected example

For notebooks that load environment variables with `python-dotenv`, create a local `.env` file in the repository root:

```dotenv
OPENAI_API_KEY=your_api_key_here
```

Other examples may need additional provider credentials, an Ollama service and downloaded model, or a LangSmith configuration. Set only what the selected example uses. The repository's `.gitignore` excludes `.env`; keep credentials out of notebook cells and saved outputs as well.

### 4. Open a notebook

```bash
jupyter lab
```

Choose the virtual environment's Python kernel, open the relevant notebook, and review its setup cells, model names, and file paths before running it. Some examples use external APIs or local services and require their own configuration.

## Learning Scope

This fork is intended for study and experimentation. Notebook outputs are examples from individual runs, rather than a benchmark or a guarantee of current compatibility. Personal exercises and adaptations should be read in the context of the original lessons.

## Credits & Resources

- **Original repository:** [Alireza-Akhavan/Agentic_AI](https://github.com/Alireza-Akhavan/Agentic_AI)
- **Course slides / channel:** [agentic_llm](https://t.me/agentic_llm)
- **Learning fork maintained by:** [Iman Gandomi](https://github.com/ImanGandomi)

Credit for the original teaching material and examples remains with the upstream authors and contributors.
