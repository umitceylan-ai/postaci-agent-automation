# POSTACI — Multi-Agent Workflow Automation

A Google Apps Script-based workflow automation project for coordinating AI agents and managing task delivery.

## Project Overview

- Multi-agent task routing
- Google Sheets-based task management
- Scheduled workflow checks
- Duplicate prevention
- Delivery acknowledgments
- Human-supervised automation

## System Architecture

```mermaid
flowchart TD
    A[Human Supervisor] --> B[Google Sheets Task Queue]
    B --> C[POSTACI - Apps Script]
    C --> D{New Task?}
    D -->|Yes| E[Assigned AI Agent]
    D -->|No| F[Wait]
    E --> G[Delivery Acknowledgment]
    G --> H[Status and Reporting]
    H --> I[Human Review]
```

## Technical Case Studies

- [English Technical Case Study](POSTACI-EN.pdf)
- [Türkçe Teknik Vaka Çalışması](POSTACI-TR.pdf)

## Technologies

- Google Apps Script
- Google Sheets
- Google Drive
- AI Agent Coordination

## Project Status

- Initial task routing: Tested
- Delivery acknowledgment: Tested
- Extended agent integration: In development
- Full autonomous operation: Not yet validated

## Security and Governance

- Human oversight
- Controlled task distribution
- Duplicate prevention
- Restricted access
- Traceable workflow records

## Türkçe Proje Özeti

POSTACI, yapay zekâ ajanları arasında görev aktarımı, teslim doğrulaması, mükerrer kayıt önleme ve merkezi iş takibi için geliştirilen bir otomasyon projesidir.

---

Developed and coordinated by Ümit Ceylan.

