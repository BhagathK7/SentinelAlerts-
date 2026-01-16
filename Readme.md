
# SentinelAlerts - Automated Drift Detection Workflow

## 📌 Project Overview

**Sentinel** is an automated operational drift detection system built as an **n8n workflow** that helps teams catch early signals of organizational and process degradation — before they escalate into critical issues.

Sentinel continuously monitors key operational signals — such as delivery delays, communication slowdowns, repeated blockers, and workload imbalance — and automatically alerts stakeholders when patterns begin drifting away from expected norms.

This workflow ingests structured data (e.g., task assignments, messages, blockers), computes meaningful signals, evaluates drift conditions deterministically, and optionally enriches alerts with AI-based plain-language explanations. Finally, it delivers professional alerts directly into Slack — making it practical for teams using collaborative communication channels.

By automating this detection process, Sentinel removes the need for manual analysis, accelerates awareness of operational issues, and gives teams early warning of risks — improving outcomes and reducing firefighting.


---

## **Workflow Overview**

1. **Merge Data**: Combines tasks, messages, and blockers datasets.  
2. **Compute Signals**: Calculates task completion times, message delays, and task reopen counts.  
3. **Drift Detection**:  
   - **Delivery Drift**  
   - **Communication Drift**  
   - **Decision Drift**  
   - **Process Drift** (using AI explanation)  
   - **Burnout Risk** (using AI explanation)  
4. **AI Integration**: Uses a model (Mistral via Ollama) to provide clear explanations for detected drifts.  
5. **Slack Alerts**: Sends professional formatted alerts to Slack with:
   - Drift Type
   - Evidence
   - AI Analysis
   - Workflow Automation Tag

---

## **Getting Started**

### **Prerequisites**

- [n8n](https://n8n.io/) installed
- Slack workspace & bot user
- AI model access (Mistral via Ollama or HuggingFace)


### **Setup Steps**

1. Import the workflow:
   - In n8n, **Workflow → Import → Select `SentinelAlerts-workflow.json`**.
2. Configure credentials:
   - Slack: Add bot token
   - AI model: Set up Ollama access
3. Add input data:
   - Place `tasks.csv`, `messages.csv`, `blockers.csv` in the workflow directory or configure external source paths.
4. Run the workflow manually or trigger automatically based on events.


## **Sample Output**
🚨Drift Alert
Type: DELIVERY_DRIFT

Evidence: Task T2 took 6 days to complete

AI Analysis:  Alert: Potential data drift detected in the credit scoring model

Implication: The credit scoring model's performance may be affected, leading to potential mispricing of credit risk. It is recommended to investigate and address the identified issues to maintain model accuracy and ensure fair lending practices.

Automated with this n8n workflow



## **Folder Structure**

SentinelAlerts-n8n-workflow/
├── SentinelAlerts-workflow.json # Exported n8n workflow
├── tasks.csv # Sample task data
├── messages.csv # Sample message data
├── blockers.csv # Sample blockers data
├── README.md # This file


## **License**
MIT License

---
