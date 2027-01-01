# Agentic Student Assistant

A command-line learning prototype that uses LangChain and a locally hosted language model to answer student-related queries through Python tools. It demonstrates LLM tool selection, deterministic calculations and lookup of fictional student records.

This is an educational demonstration, not an official university assistant. The calculation rules and student records are illustrative.

## Features

- Local model inference using Ollama and Qwen 2.5 3B.
- Six Python tools for calculations and mock student-record lookups.
- LangChain tool-calling agent with an AgentExecutor loop.
- Interactive terminal interface with verbose agent execution.
- No external LLM API key required with the default local configuration.

## Architecture

```mermaid
flowchart TD
    U[User question] --> A[LangChain AgentExecutor]
    L[Ollama - Qwen 2.5 3B] <--> A
    A --> D{Tool needed?}
    D -->|Yes| T[Execute Python tool]
    T --> R[Tool result]
    R --> A
    D -->|No| F[Final response]
    F --> O[Terminal output]
```

The application registers six Python functions as LangChain tools. The local model can select a tool and supply its arguments, and the AgentExecutor executes the tool and makes its result available to the model. The model may then invoke another tool or generate a final response.

Using Python functions for arithmetic avoids relying exclusively on free-form model calculations. The model can still choose an incorrect tool, extract incorrect arguments, or misinterpret the result.

## Available tools

| Tool | Function |
|---|---|
| Attendance Calculator | Calculates attendance percentage and applies a demonstration eligibility threshold of 75%. |
| Result Calculator | Calculates the total and average of five marks, a sample grade, and pass/fail status. |
| Fee Balance Calculator | Subtracts the amount paid from the total fee. |
| Library Fine Calculator | Calculates a sample overdue fine at ₹5 per day. |
| Hostel Fee Calculator | Multiplies the monthly fee by the number of months. |
| Student Information Tool | Retrieves a fictional record by ID from an in-memory Python dictionary. |

The calculation rules are hardcoded examples and are not institutional policy.

## Tech stack

| Component | Technology |
|---|---|
| Language | Python |
| Agent framework | LangChain / LangChain Classic |
| LLM integration | LangChain Ollama (ChatOllama) |
| Local model | Qwen 2.5 3B (`qwen2.5:3b`) |
| Tool implementation | Python functions decorated with `@tool` |
| Data storage | In-memory Python dictionary |
| Interface | Terminal |

## Getting started

### Prerequisites

- Python 3.11 or 3.12 recommended.
- Git.
- [Ollama](https://ollama.com/download) installed, with sufficient memory and disk space for the model.
- Internet access for the initial downloads.

### 1. Clone the repository

```bash
git clone https://github.com/DhruvK99/agentic-student-assistant.git
cd agentic-student-assistant
```

### 2. Set up Ollama

Start the Ollama application or service. If it is not already running, start it in a separate terminal:

```bash
ollama serve
```

Download the configured model:

```bash
ollama pull qwen2.5:3b
ollama list
```

### 3. Create and activate a virtual environment

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

The dependency file lists the packages used by the script without pinning versions. Compatibility may vary as the libraries are updated.

### 5. Run the assistant

```bash
python SmartCollegeAssisstant.py
```

Type a question at the `You:` prompt. Enter `exit` to quit. The agent's verbose mode displays execution information in the terminal.

If the application cannot connect to Ollama, confirm that the local service is running and that the configured model is installed.

## Example queries

These are sample inputs and expected tool results, not recorded end-to-end model responses.

| Query | Expected tool result |
|---|---|
| I attended 30 out of 40 classes. Am I eligible? | 75% attendance; eligible under the demo rule. |
| Calculate my result for five marks of 80 each. | Total 400; average 80; grade B; passed. |
| My total fee is ₹10,000 and I paid ₹7,500. What is left? | ₹2,500 balance. |
| What is the fine for a library book returned seven days late? | ₹35. |
| Calculate three months of hostel fees at ₹6,000 per month. | ₹18,000. |
| Show student S1. | Matching fictional student record. |

## Project structure

```text
agentic-student-assistant/
├── SmartCollegeAssisstant.py
├── requirements.txt
├── .gitignore
└── README.md
```

The Python script contains model configuration, tool definitions, mock records, agent construction and the terminal loop.

## Testing and limitations

The repository does not contain an automated test suite or an end-to-end accuracy benchmark.

- Tool routing and argument extraction depend on the local model; deterministic calculations do not guarantee correct final answers.
- The attendance calculator does not handle a total of zero classes.
- Numeric inputs are not comprehensively validated. Negative values and out-of-range marks can produce misleading results.
- Student records are hardcoded and fictional. The application does not use a real database or university API.
- Conversation history is not retained between independent requests or across restarts.
- The application has no authentication or access controls. Do not enter real student information.
- Local inference performance depends on the hardware, model and library compatibility.

## Future improvements

- Add validation for the calculator inputs, including zero-class attendance.
- Add unit tests for all six tools and evaluate agent tool selection separately.
- Pin compatible dependency versions.
- Introduce session-based conversation memory and verified data sources.

## References

- [LangChain documentation](https://docs.langchain.com/)
- [Ollama documentation](https://docs.ollama.com/)
- [Qwen 2.5 model on Ollama](https://ollama.com/library/qwen2.5)
