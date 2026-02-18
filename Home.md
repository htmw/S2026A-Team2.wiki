# DataWeave - Pace University Capstone Project

A Distributed Dual-Agent Framework for Semantic CSV Mapping and Deterministic Data Aggregation

---

# Project Description

DataWeave is a distributed dual-agent AI framework that automates semantic schema mapping and deterministic aggregation of fragmented CSV datasets.

Enterprise data often exists in inconsistent and poorly documented CSV files. Manual schema alignment is time-consuming, and single-agent LLM workflows frequently hallucinate join logic or produce unsafe transformations.

DataWeave addresses this by separating semantic reasoning from deterministic execution:

- **Architect Agent (Mapper)** infers schema relationships and generates ER diagrams and a standardized data dictionary.
- **Engineer Agent (Aggregator)** translates validated mappings into executable transformation logic while enforcing strict mathematical invariants to preserve data integrity.

The system integrates Human-in-the-Loop validation checkpoints and operates within a distributed multi-node environment to ensure reliability and scalability.

---

# Team Members

<table>
<tr>
<td align="center" width="220">
<img src="UPLOAD_IMAGE_LINK" width="140"/><br/><br/>
<b>Tenzing Salaka</b><br/>
<br/>
<a href="mailto:ts59793n@pace.edu">ts59793n@pace.edu</a>
</td>

<td align="center" width="220">
<img src="UPLOAD_IMAGE_LINK" width="140"/><br/><br/>
<b>Orges Velia</b><br/>
<br/>
<a href="ov44993n@pace.edu">ov44993n@pace.edu</a>
</td>

<td align="center" width="220">
<img src="UPLOAD_IMAGE_LINK" width="140"/><br/><br/>
<b>Kushwanth Reddy Nomula</b><br/>
<br/>
<a href="mailto:kn51033n@pace.edu">kn51033n@pace.edu</a>
</td>
</tr>

<tr>
<td align="center" width="220">
<img src="UPLOAD_IMAGE_LINK" width="140"/><br/><br/>
<b>Priya Prajapati</b><br/>
<br/>
<a href="mailto:pp21781n@pace.edu">pp21781n@pace.edu</a>
</td>

<td align="center" width="220">
<img src="UPLOAD_IMAGE_LINK" width="140"/><br/><br/>
<b>Shreya Kuvalekar</b><br/>
<br/>
<a href="mailto:sk96858n@pace.edu">sk96858n@pace.edu</a>
</td>

<td align="center" width="220">
<img src="UPLOAD_IMAGE_LINK" width="140"/><br/><br/>
<b>Meghana Ventrapragada</b><br/>
<br/>
<a href="mailto:mv89683n@pace.edu">mv89683n@pace.edu</a>
</td>
</tr>
</table>

---

# Project Design

## Dual-Agent Architecture

DataWeave separates semantic reasoning from deterministic execution to improve reliability and reduce hallucinations in automated data integration workflows.

### Architect Agent (Mapper)

- Profiles CSV schemas and sample rows  
- Infers primary–foreign key relationships  
- Generates a Mermaid.js Entity Relationship Diagram (ERD)  
- Produces a standardized data dictionary  

The Architect focuses solely on semantic modeling and relationship inference.

---

### Engineer Agent (Aggregator)

- Translates validated mappings into Python transformation code (Polars/Pandas)  
- Performs schema casting, joins, and aggregation  
- Produces a cleaned dataset and validation report  

The Engineer executes transformations under strict deterministic safeguards.

---

## Deterministic Validation

To prevent unsafe joins and unintended row explosions, the Engineer Agent enforces the following invariant during aggregation:

```
R_final ≤ R_source1 × R_source2

```

---

# Languages and Tools

---

## Languages & Frameworks

<table>
<tr>

<td align="center" width="130">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="45"/><br/>
Python
</td>

<td align="center" width="130">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/langchain.svg" height="45"/><br/>
LangChain
</td>

<td align="center" width="130">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/langchain.svg" height="45"/><br/>
LangGraph
</td>

<td align="center" width="130">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" height="45"/><br/>
FastAPI
</td>

<td align="center" width="130">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="45"/><br/>
Docker
</td>

</tr>
</table>

---

## Data Processing & Validation

<table>
<tr>

<td align="center" width="150">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" height="45"/><br/>
Pandas
</td>

<td align="center" width="150">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/polars.svg" height="45"/><br/>
Polars
</td>

<td align="center" width="150">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="45"/><br/>
Pydantic
</td>

</tr>
</table>

---

## LLM Inference (Local)

<table>
<tr>

<td align="center" width="180">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/huggingface.svg" height="45"/><br/>
Quantized Open-Source LLM
</td>

<td align="center" width="150">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/nvidia.svg" height="45"/><br/>
vLLM
</td>

</tr>
</table>

---

## Storage

<table>
<tr>

<td align="center" width="160">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="45"/><br/>
PostgreSQL
</td>

<td align="center" width="160">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/sqlite.svg" height="45"/><br/>
SQLite
</td>

</tr>
</table>

---

## Infrastructure & Deployment

<table>
<tr>

<td align="center" width="150">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="45"/><br/>
Docker
</td>

<td align="center" width="150">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/tailscale.svg" height="45"/><br/>
Tailscale
</td>

<td align="center" width="150">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/uvicorn.svg" height="45"/><br/>
Uvicorn
</td>

<td align="center" width="150">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/nvidia.svg" height="45"/><br/>
NVIDIA GPU (Local Inference Node)
</td>

</tr>
</table>

---

## UI

<table>
<tr>

<td align="center" width="160">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/streamlit.svg" height="45"/><br/>
Streamlit
</td>

</tr>
</table>

---

## Collaboration & Development Tools

<table>
<tr>

<td align="center" width="120">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" height="40"/><br/>
GitHub
</td>

<td align="center" width="120">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" height="40"/><br/>
VS Code
</td>

<td align="center" width="120">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/slack/slack-original.svg" height="40"/><br/>
Slack
</td>

<td align="center" width="120">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jira/jira-original.svg" height="40"/><br/>
Jira
</td>

</tr>
</table>

</div>

---

# CS691 - Spring 2026 Deliverables

---

## Presentations (Sprint Reviews)

### Sprint 0

0a. [Watch Sprint 0 Presentation Video](#cs691---spring-2026-deliverables) | [Click here to download mp4 file](#cs691---spring-2026-deliverables)  
0b. [View Sprint 0 Presentation Slides as PDF](#cs691---spring-2026-deliverables) | [Download Sprint 0 Presentation Slides as PowerPoint](#cs691---spring-2026-deliverables)

---

## Sprint Planning

 [Watch Sprint 1 Planning Video](#cs691---spring-2026-deliverables) | [Click here to download mp4 file](#cs691---spring-2026-deliverables)

## Retrospectives

 [Watch Sprint 0 Retrospective Video](#cs691---spring-2026-deliverables) | [Click here to download mp4 file](#cs691---spring-2026-deliverables)

---

## Team Working Agreement

[Team Working Agreement as PDF](#cs691---spring-2026-deliverables) | [Team Working Agreement as Word Document](#cs691---spring-2026-deliverables)

---

# Additional Project Artifacts

---

## Product Personas

- [Persona 1 – Data Engineer](#additional-project-artifacts)  
- [Persona 2 – BI Analyst](#additional-project-artifacts)
- [Persona 3](#additional-project-artifacts)

