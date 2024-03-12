# AgentMatrix

An orchestration framework designed for managing distributed AI agents, providing robust systems for context handling, integration of skill services, and rigorous system safety signaling.

AgentMatrix acts as the central nervous system for deploying, managing, and monitoring autonomous AI agents, ensuring they operate within defined context boundaries and adhere to strict safety protocols in distributed environments.

## Features

- **Distributed Agent Orchestration:** Manages the lifecycle and coordination of multiple distributed AI agents, typically deployed via Kubernetes workloads.
- **Context Management:** Implements sophisticated systems (`greenlet_context`, `contextual_memory_reconciler`) for storing, retrieving, and reconciling long-term context required by agents.
- **Skill Service Integration:** Provides mechanisms to connect agents to external or internal skill services, enabling agents to utilize diverse capabilities.
- **System Safety Signaling:** Incorporates dedicated modules (`safety_signal`, `snc_governance_v2`) to monitor and enforce system safety boundaries and operational constraints.
- **Advanced Data Handling:** Features integration layers for core functionalities such as detailed system information retrieval (`system_info`), JSON I/O helper utilities, file upload handling, and structured knowledge storage (via connections implied by `qdrant_service` and `journal_system`).
- **Provider/API Interface:** Includes modules for interfacing with external systems and AI providers (`anthropic_provider`) and direct communication endpoints for interaction (`chat_reple`).

## Installation

### Prerequisites

This project requires Python and appropriate environment setup to run agent orchestration tasks and dependencies. Specific environment management relies on configuration YAML files for deployment.

### Setup Instructions

1. **Review Configuration:** Prepare required system definitions by verifying files such as `kubernetes_workload_version.yaml` and `machine_fixture.yaml` to define the environment.
2. **Install Dependencies:** Ensure all required Python packages and dependencies are installed.
3. **Initialize Runtime:** Execute the main launch script to initiate the orchestration framework and start the agent execution environment:

   ```bash
   python launch.py
   ```

## Framework Components

AgentMatrix relies on a modular architecture implemented across the following key directories and modules:

*   **Orchestration & Deployment:** Handles workload definition and deployment artifacts.
*   **Agent & Context Core:** Manages the state, context, and memory reconciliation for all agents.
*   **Safety & Governance:** Implements mechanisms for system safety monitoring and governance protocols.
*   **Data & Interaction Layer:** Provides utilities for system monitoring, I/O, file handling, and integration with external skill/knowledge services.
*   **Execution Engine:** Contains the runner logic (`docker_runner`) and core logic structures.