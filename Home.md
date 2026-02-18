# DataWeave - Pace University Capstone Project

Distributed AI Framework for Semantic CSV Mapping & Deterministic Data Aggregation

---

# Project Description

DataWeave is a distributed, dual-agent AI system designed to automate schema inference, safe joins, and aggregation of fragmented CSV datasets.

In enterprise environments, data often resides in inconsistent and poorly documented CSV files. Manual schema mapping is labor-intensive, and existing LLM-based tools frequently hallucinate join logic or fail to preserve row-count integrity.

DataWeave solves this by separating semantic reasoning from deterministic execution:

- Architect Agent (Mapper) infers schema relationships and generates ER diagrams.
- Engineer Agent (Aggregator) executes validated joins and enforces strict mathematical invariants.

The system integrates Human-in-the-Loop validation checkpoints and runs on a distributed multi-node GPU architecture to ensure enterprise-grade reliability.

Invariant enforced:

```
R_final ≤ R_source1 × R_source2
```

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

### Dual-Agent Architecture

Architect Agent (Mapper):
- Profiles CSV headers and sample data
- Identifies primary and foreign keys
- Generates Mermaid.js ER Diagram
- Produces standardized Data Dictionary

Engineer Agent (Aggregator):
- Converts mapping logic into Python (Polars/Pandas)
- Performs schema casting
- Executes joins and deduplication
- Enforces deterministic invariant validation

### Distributed Infrastructure

- Primary Node (Inference): RTX 5070 Ti + Quantized gpt-oss-20b via vLLM + Docker
- Secondary Node (Control & UI): Streamlit Dashboard + Orchestration
- Networking: Tailscale + FastAPI + Uvicorn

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

## ML & Data Processing

<table>
<tr>

<td align="center" width="140">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" height="45"/><br/>
Pandas
</td>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/polars.svg" height="45"/><br/>
Polars
</td>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/openai.svg" height="45"/><br/>
gpt-oss-20b
</td>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/docker.svg" height="45"/><br/>
vLLM
</td>

</tr>
</table>

---

## Infrastructure & Networking

<table>
<tr>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/tailscale.svg" height="45"/><br/>
Tailscale
</td>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/uvicorn.svg" height="45"/><br/>
Uvicorn
</td>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/nvidia.svg" height="45"/><br/>
RTX 5070 Ti
</td>

</tr>
</table>

---

## UI

<table>
<tr>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/streamlit.svg" height="45"/><br/>
Streamlit
</td>

<td align="center" width="140">
<img src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/gradio.svg" height="45"/><br/>
Gradio
</td>

</tr>
</table>

---

## Tools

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

1. [Watch Sprint 1 Presentation Video](PASTE_VIDEO_LINK_HERE)  
1a. [View Sprint 1 Presentation Slides as PDF](PASTE_PDF_LINK_HERE)  
1b. [Download Sprint 1 Presentation Slides as PowerPoint](PASTE_PPT_LINK_HERE)

---

## Sprint Burndown Charts and Completed Tasks

1. [Sprint 0 Completed Tasks](Sprint-0)  

---

## Team Working Agreement

[Team Working Agreement as PDF](PASTE_PDF_LINK_HERE)  
[Download Team Working Agreement as Word Document](PASTE_WORD_LINK_HERE)

---

# Additional Project Artifacts

---

## Product Personas

- [Persona 1 – Data Engineer](Persona-1)  
- [Persona 2 – BI Analyst](Persona-2)
- [Persona 3](Persona-3)

