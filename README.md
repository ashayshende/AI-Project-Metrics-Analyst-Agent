# AI-Project-Metrics-Analyst-Agent
AI-powered Project Metrics Analyst Agent that answers Agile delivery questions using CSV data. It classifies questions, creates and validates analysis plans, generates and evaluates pandas code, executes it, and summarizes data-driven insights for project managers.

## Features

The AI Project Metrics Analyst Agent includes the following key features:

### 1. Natural Language Question Answering

Users can ask project metrics questions in plain English, such as:

- Which components have the highest number of production defects?
- Which assignee has the highest open workload?
- Which sprint had the lowest velocity?
- Which backlog items are overdue?

The agent converts these business questions into structured analysis steps.

---

### 2. Schema-Grounded Reasoning

The agent is grounded in the available CSV schema. The schema acts as the single source of truth for:

- Available CSV files
- Column names
- Column meanings
- Relevant relationships between datasets

This reduces the risk of the LLM inventing unavailable files, columns, or data fields.

---

### 3. Hallucination Reduction Through Guardrails

The solution is designed to reduce LLM hallucination by enforcing rules such as:

- Use only the provided CSV files.
- Use only columns present in the schema.
- Do not fabricate metrics, values, or business conclusions.
- Generate answers only from executed code results.
- Validate plans before generating code.

This makes the agent more reliable than a direct “question-to-code” LLM call.

---

### 4. Multi-Node Agentic Workflow

The solution uses a structured multi-node workflow instead of a single LLM prompt. Each node has a specific responsibility:

- Question classification
- Planning
- Plan validation
- Replanning
- Code generation
- Code evaluation
- Code execution
- Final analysis generation

This separation improves reliability, maintainability, and debugging.

---

### 5. Question Classification

The agent first classifies the user question into a project analytics category. This helps the planner understand the type of analysis required, such as:

- Defect analysis
- Workload analysis
- Velocity analysis
- Backlog analysis
- Release analysis
- Capacity analysis
- Trend analysis

---

### 6. Plan-First Approach

Before generating code, the agent creates a step-by-step analysis plan.

The plan identifies:

- Required CSV files
- Required columns
- Filters
- Joins
- Aggregations
- Sorting logic
- Expected output

This improves transparency and makes the reasoning process easier to inspect.

---

### 7. Plan Validation Before Code Generation

The plan validator checks whether the generated plan is:

- Aligned with the user question
- Feasible using the available schema
- Using valid files and columns
- Sufficiently detailed for code generation
- Free from unsupported assumptions

Only approved plans are passed to the code generator.

---

### 8. Replanning Loop

If the plan validator rejects a plan, the replanner revises it using the rejection reason.

The replanning loop helps the agent recover from incomplete or incorrect plans instead of failing immediately.

A maximum replan count is used to prevent infinite loops.

---

### 9. Controlled Code Generation

The code generator creates Python/pandas code only after the plan has been approved.

This ensures the generated code is based on:

- The user question
- The validated analysis plan
- The available CSV schema
- The actual CSV file names

---

### 10. Code Evaluation

Before execution, the generated code is evaluated for correctness and alignment with the plan.

The evaluator checks whether the code:

- Uses the correct CSV files
- Uses valid columns
- Implements the approved plan
- Produces the expected output
- Avoids unsupported assumptions

---

### 11. Code Execution Against Actual Data

The generated code is executed against the project metrics CSV files.

The final answer is based on the actual execution result, not on the LLM’s imagination.

---

### 12. Business-Friendly Analysis Generation

The final analysis generator converts the execution result into a clear, business-friendly response.

The output is intended for project managers, scrum masters, delivery leads, and stakeholders.

It focuses on:

- Key findings
- Business interpretation
- Delivery impact
- Potential risks
- Suggested next steps, where appropriate

---

### 13. Transparent and Debuggable Design

Because each step is separated into a node, the workflow is easier to debug.

For each user question, you can inspect:

- Classification result
- Initial plan
- Validation result
- Rejection reason
- Revised plan
- Generated code
- Code evaluation result
- Execution output
- Final analysis

This makes the project suitable for learning, demonstration, and future extension.

---

### 14. Modular and Extensible Architecture

The solution can be extended by adding new nodes, datasets, or capabilities.

Possible extensions include:

- Chart generation
- SQL database support
- LangGraph orchestration
- Streamlit user interface
- Jira or Azure DevOps integration
- Memory for prior questions
- Automated test cases
- More advanced analytics categories

---

### 15. Practical Project Management Use Case

This project is not just a technical GenAI demo. It is aligned with real project/program management needs such as:

- Defect trend analysis
- Sprint performance analysis
- Workload visibility
- Backlog health monitoring
- Release readiness review
- Delivery predictability analysis
- Data-driven stakeholder reporting
