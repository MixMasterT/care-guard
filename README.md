# Care Guard: Agentic AI for Remote Cardiac Patient Monitoring

![Status](https://img.shields.io/badge/status-prototype-orange)
![Python](https://img.shields.io/badge/python-3.10--3.13-blue)
![CrewAI](https://img.shields.io/badge/CrewAI-verified%20Nov%202026-brightgreen)
![LangGraph](https://img.shields.io/badge/LangGraph-re--verification%20in%20progress-yellow)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Care Guard explores whether agentic AI can help clinicians monitor high-risk cardiac patients, at home or in an inpatient setting. A simulated device stream feeds live vitals into a monitoring dashboard. When a clinician runs an analysis, a team of AI agents reviews the captured biometrics alongside the patient's medical history and returns a structured triage decision: priority, rationale, emergency flags and recommended follow-ups. In a real deployment, that output would drive alerts to nurses and physicians, so they spend less time watching streams and catch deterioration earlier.

It was built as an internal hackathon entry. The same monitoring pipeline runs against interchangeable agent frameworks (CrewAI and LangGraph), so the two approaches can be compared on identical inputs.

> **Status: Prototype.** CrewAI flow verified end to end in November 2026. LangGraph flow is being re-verified. All patient data is synthetic.

![Patient monitor dashboard streaming live vitals and EKG for a simulated patient](screenshots/patient-vitals-simulation-UI.png)

<table>
  <tr>
    <td width="50%"><img src="screenshots/patient-monitor-in-progress.png" alt="Agentic monitor showing a CrewAI analysis in progress"></td>
    <td width="50%"><img src="screenshots/sample-JSON-result-for-critical-patient.png" alt="Structured triage result for a patient with critical findings"></td>
  </tr>
  <tr>
    <td align="center"><em>An analysis running against the CrewAI crew</em></td>
    <td align="center"><em>Structured triage output for a critical patient</em></td>
  </tr>
</table>

## How It Works

1. **Stream.** A biometric scenario server simulates bedside or wearable devices, streaming heart rate, EKG rhythm, SpO2, blood pressure, temperature and respiration. Scenarios cover normal, irregular and critical presentations.
2. **Monitor.** A Streamlit dashboard shows the live vitals and EKG trace for the selected patient and buffers the incoming events.
3. **Analyze.** "Run Analysis" sends the buffered biometrics, the patient's FHIR medical record and pain-diary history to the selected agent framework. The CrewAI implementation uses three agents: a **Biometric Data Reviewer**, a **Senior Cardiac Care Triage Nurse** and a **Medical Records Specialist**.
4. **Decide.** The agents return a validated, structured result (Pydantic models shared across frameworks) that downstream alerting could consume:

```json
{
  "summary": "Patient presents with a progressive increase in pain levels and significant fatigue over the past week...",
  "triage_decision": {
    "action": "Immediate evaluation by a physician",
    "priority": "high",
    "rationale": "The combination of elevated temperature, hypoxemia, and ST elevation represents concerning signs that require swift intervention.",
    "followups": ["Schedule chest X-ray and EKG.", "Assess respiratory function and consider oxygen therapy."],
    "emergency_flags": ["hypoxemia", "elevated temperature", "ST elevation"],
    "requires_immediate_action": true
  },
  "findings": ["..."],
  "recommendations": ["..."]
}
```

Full output from a real CrewAI run, including findings with confidence and risk levels: [`critical-patient-crewai.json`](docs/sample-output/critical-patient-crewai.json)

## Tech Stack

- **Agent frameworks:** CrewAI, LangGraph (pluggable through a shared integration layer)
- **LLM:** OpenAI `gpt-4o-mini` by default (CrewAI can use any LiteLLM-supported model through the `MODEL` environment variable)
- **Data:** synthetic FHIR patient records (Synthea-style), generated pain diaries, scripted biometric scenarios
- **Retrieval (optional):** OpenSearch knowledge base for RAG-enhanced medical context
- **App:** Python, Streamlit, Plotly, WebSockets and TCP streaming, Pydantic, uv

## Quick Start

**Prerequisites:** [uv](https://docs.astral.sh/uv/) (it installs the right Python version for you), Docker (only for the optional OpenSearch knowledge base), and an OpenAI API key.

### Setup

```bash
git clone https://github.com/MixMasterT/care-guard.git && cd care-guard
uv sync --python 3.12
cp .env.example .env   # then set OPENAI_API_KEY; the other keys are optional
```

### Run

1. **Open four terminal windows, each starting in the project root directory**

2. **Terminal 1: Start the biometric server**

   ```bash
   # Start the biometric scenario server (simulates medical device data)
   uv run python patient/biometric_scenario_server.py
   ```

   This server simulates IoT medical devices and streams biometric events to the monitoring system.

3. **Terminal 2: Start OpenSearch in Docker**

   ```bash
   # Navigate to the OpenSearch directory
   cd opensearch/

   # Start OpenSearch using Docker Compose
   docker-compose up -d

   # Verify OpenSearch is running (should show "green" status)
   curl http://localhost:9200/_cluster/health
   ```

4. **Terminal 3: Start the main patient monitor**

   ```bash
   # Start the main monitoring dashboard
   uv run streamlit run patient/monitor.py
   ```

   The main monitor will open at `http://localhost:8501` and display real-time patient data.

5. **Terminal 4: Start the agentic monitor (when needed)**

   ```bash
   # Start the agentic analysis monitor
   uv run streamlit run patient/agentic_monitor_app.py --server.port 8502
   ```

   This opens at `http://localhost:8502` and runs when you click "Run Analysis" in the main monitor.

**Note**: The biometric scenario server (Terminal 1) must be running for the patient monitor to receive heartbeat data and run scenarios.

## Documentation

### Core System

- **[Patient Monitoring System](patient/README.md)** - Main monitoring dashboard and biometric data handling
- **[Integration Layer](patient/integrations/README.md)** - How to add new agentic AI frameworks

### Agentic AI Solutions

- **[CrewAI Solutions](crew/README.md)** - CrewAI-based cardiac monitoring and knowledge base research
- **[LangGraph Solutions](langgraph_agents/README.md)** - LangGraph-based patient monitoring workflows

### Supporting Systems

- **[OpenSearch RAG](opensearch/README.md)** - Knowledge base and RAG integration for enhanced medical insights
- **[Shared Types](agentic_types/)** - Common data models used across all frameworks

## System Architecture

### 1. Biometric Scenario Server (`patient/biometric_scenario_server.py`)

**Purpose**: Simulates IoT medical monitoring devices by streaming realistic biometric data

**Implementation**:

- **TCP Socket Server** (port 5000): Handles primary client connections and commands
- **WebSocket Server** (port 8092): Provides real-time event broadcasting for web components
- **Scenario Engine**: Loads predefined biometric patterns (normal, irregular, critical) from JSON files
- **Event Streaming**: Sends timestamped biometric events with realistic timing intervals
- **Command Interface**: Accepts start/stop scenario commands from monitoring applications

**Data Flow**: Reads scenario JSON files → Processes timing intervals → Broadcasts events via TCP and WebSocket → Maintains client connection state

### 2. Main Patient Monitor (`patient/monitor.py`)

**Purpose**: Real-time patient monitoring dashboard with live biometric visualization

**Implementation**:

- **Streamlit Dashboard**: Main interface for patient selection and monitoring
- **Real-time Data Display**: Live heartbeat visualization, EKG charts, and patient timelines
- **Biometric Buffer**: Collects and stores streaming biometric events in `simulation_biometrics.json`
- **Patient FHIR Records**: Parses and displays patient medical history from generated records
- **Scenario Controls**: Buttons to trigger different biometric scenarios (normal, irregular, critical)
- **Agentic Integration**: "Run Analysis" button that launches the agentic monitor

**Data Flow**: Receives biometric events → Updates real-time displays → Stores events in buffer → Triggers agentic analysis when requested

### 3. Agentic Monitor App (`patient/agentic_monitor_app.py`)

**Purpose**: Dedicated interface for running and monitoring AI-powered patient analysis

**Implementation**:

- **Separate Streamlit App**: Runs on port 8502 to avoid conflicts with main monitor
- **Background Analysis**: Launches agentic analysis in background threads for non-blocking operation
- **Progress Monitoring**: Real-time progress bars and status updates during analysis
- **Result Display**: Structured presentation of medical analysis findings and recommendations
- **Log Integration**: Reads analysis results from `patient/agentic_monitor_logs/` directory

**Data Flow**: Receives analysis requests → Launches agentic frameworks → Monitors progress → Displays structured results → Writes logs to filesystem

## Adding New Agentic Frameworks

The system is designed to support multiple agentic AI frameworks. See the **[Integration Layer Documentation](patient/integrations/README.md)** for detailed instructions on adding new frameworks.

### Quick Integration Steps:

1. Create integration class inheriting from `BaseIntegration`
2. Implement `run_agentic_analysis()` and `test_availability()` methods
3. Register in `patient/integrations/__init__.py`
4. Add to monitor dropdown in `patient/monitor.py`

## Data Flow Overview

```
Biometric Server (Terminal 1)
    ↓ streams biometric events
Main Monitor (Terminal 3, port 8501)
    ↓ displays real-time data
    ↓ user clicks "Run Analysis"
Agentic Monitor (Terminal 4, port 8502)
    ↓ prepares data for agentic framework
    ↓ runs analysis (CrewAI, LangGraph, etc.)
    ↓ optionally queries OpenSearch RAG (Terminal 2, port 9200)
    ↓ writes results to logs
```

## Key Features

- **Real-time Monitoring**: Live biometric data streaming with animated visualizations
- **Scenario Simulation**: Predefined medical scenarios for testing and demonstration
- **Patient Records**: FHIR-based patient data display and timeline visualization
- **Multi-Framework AI**: Support for CrewAI, LangGraph, and extensible framework architecture
- **Non-blocking UI**: Background analysis execution with real-time progress updates
- **Structured Output**: Standardized medical analysis results with actionable recommendations
- **RAG Enhancement**: Optional knowledge base integration via OpenSearch for enhanced medical insights

## File Structure

```
care-guard/
├── patient/                        # Patient monitoring system
│   ├── biometric_scenario_server.py    # IoT device simulator
│   ├── monitor.py                      # Main monitoring dashboard
│   ├── agentic_monitor_app.py         # AI analysis interface
│   ├── agentic_monitor_logs/          # Analysis results and logs
│   ├── biometric/                     # Scenario data files
│   ├── generated_medical_records/     # Patient FHIR data
│   └── integrations/                  # Framework integration layer
├── crew/                           # CrewAI-based solutions
│   ├── cardio_monitor/             # Cardiac monitoring crew
│   └── knowledge_base_crew/        # Medical knowledge research crew
├── langgraph_agents/               # LangGraph-based solutions
│   ├── workflows/                  # Patient monitoring workflows
│   └── agents/                     # Individual agent implementations
├── opensearch/                     # Knowledge base for RAG enhancement
│   ├── docker-compose.yml          # OpenSearch container setup
│   └── [RAG utilities]             # Document indexing and search tools
├── agentic_types/                  # Shared data models and types
├── docs/sample-output/              # Example agent output from real runs
├── screenshots/                    # Images used in this README
└── utils/                          # Shared utilities and helpers
```

## Roadmap

- Re-verify the LangGraph flow and add `langchain-openai` to the project dependencies
- Move off `gpt-4o-mini` ahead of OpenAI's January 2027 retirement of that model
- Add a native Anthropic (Claude) agent implementation as a third framework
- Record the run's real start and completion times in results (the triage agent currently copies a timestamp from the source data)

## Disclaimer

This is a research prototype built on synthetic data. It is not a medical device, has not been clinically validated, and must not be used for real patient care.

## Troubleshooting

- **Port Conflicts**: Ensure ports 5000, 8501, and 8502 are available
- **Dependencies**: Run `uv sync` in project root if you encounter import errors
- **Biometric Data**: The main monitor requires the biometric server to be running first
- **Analysis Launch**: Agentic analysis only works when both monitors are running
- **OpenSearch**: If using RAG features, ensure OpenSearch is running via Docker Compose

## Contributing

See individual solution documentation for framework-specific contribution guidelines:

- [CrewAI Solutions](crew/README.md)
- [LangGraph Solutions](langgraph_agents/README.md)
- [Integration Layer](patient/integrations/README.md)
