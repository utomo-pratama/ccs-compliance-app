# CCS Compliance Navigator — Indonesia Regulatory Framework

**Version 1.0**
**Developed by Utomo Pratama (CCS Lab — LEMIGAS)**

> **Live Demo:** [Open CCS Compliance Navigator](https://utomo-pratama.github.io/Yccs-compliance-app/index.html) 

| | |
|---|---|
| **Status** | ✅ Stable (v1.0) |
| **Stack** | Vanilla HTML / CSS / JavaScript — zero dependencies |
| **Hosting** | GitHub Pages, any static server, or local file |
| **License** | See [LICENSE](LICENSE) |

---

## 1. Overview

The **CCS Compliance Navigator** is an open-source, single-page web application designed to guide Carbon Capture and Storage (CCS) project stakeholders through Indonesia's regulatory and technical standards framework. It provides an interactive compliance tracking workflow that maps every requirement across the full CCS project lifecycle — from initial screening and pre-feasibility through permitting, injection operations, monitoring/reporting/verification (MRV), and site closure/post-closure stewardship.

The application is built as a self-contained HTML file with no back-end server, database, or build step required. It can be accessed directly via GitHub Pages, downloaded and opened locally in any modern browser, or hosted on any static web server. All user progress (checked items, flagged risks) is stored in the browser's `localStorage`, so each user's compliance data stays private on their own device and persists across sessions without requiring an account or internet connection after the initial page load.

---

## 2. Purpose and Target Users

This tool addresses the complexity of navigating Indonesia's multi-layered CCS regulatory landscape, which involves presidential regulations (Perpres), ministerial regulations (Permen ESDM), and internationally adopted ISO/SNI technical standards — all of which must be applied in parallel across different project stages.

Target users include:

- **Project Developers / Operators** — tracking compliance obligations for CCS project development and operations.
- **Consultants / Advisors** — providing regulatory and technical advisory services to CCS projects.
- **Regulators / Reviewers** — evaluating submissions and verifying compliance completeness.
- **Engineering / Technical Teams** — ensuring technical design and execution meets ISO/SNI and regulatory requirements.

---

## 3. Regulatory and Standards Coverage

The application incorporates **7 regulations and standards** that together form the backbone of Indonesia's CCS regulatory framework:

### 3.1 Indonesian Regulations

| Regulation | Scope |
|---|---|
| **Peraturan Presiden No. 14 Tahun 2024** | Primary CCS framework regulation: WIPK, permits (Izin Eksplorasi, Izin Operasi Penyimpanan), ZTI, MRV, SPE GRK certification, post-closure liability transfer |
| **Permen ESDM No. 2 Tahun 2023** | CCS/CCUS implementation within upstream oil & gas operations under Kontrak Kerja Sama (KKS) |
| **Permen ESDM No. 16 Tahun 2024** | Implementing regulation for WIPK allocation, auction/selection procedures, exploration permits, transport permits, storage permits, beneficial ownership disclosure |

### 3.2 ISO/SNI Technical Standards

| Standard | Scope |
|---|---|
| **ISO 27914:2017** | Geological storage of CO₂ — management systems, site screening/selection/characterization, risk management, well infrastructure, injection operations, monitoring & verification, site closure |
| **ISO/TR 27915:2017** | Quantification and verification (Q&V) of GHG emissions from CCS projects — system boundaries, quantification methodologies, measurement/monitoring, environmental impacts (EIA/LCA), data management/reporting/verification |
| **ISO/TR 27918:2018** | Lifecycle risk management for integrated CCS projects — overarching and crosscutting risks, policy/financial uncertainties, CO₂ stream specification risks, corrosion, material compatibility |
| **ISO/TR 27923:2022** | Injection operations, infrastructure and monitoring — well design, surface infrastructure, injection operations, CO₂ storage in petroleum reservoirs (EOR), monitoring methods, decommissioning, case studies from operating projects |

All ISO clause structures referenced in the application have been verified against the actual ISO documents published by ISO/TC 265 (Carbon dioxide capture, transportation, and geological storage).

---

## 4. Application Features

### 4.1 Compliance Dashboard

The main dashboard provides a real-time overview of compliance status:

- **Overall Compliance Percentage** — aggregated across all five project stages.
- **Items Completed** — total count of checked requirements out of the full checklist.
- **Risk Flags** — number of items manually flagged or auto-detected as compliance gaps.
- **Stage Pipeline** — visual pipeline showing per-stage completion percentages with clickable navigation.
- **Next Step Guidance** — dynamically identifies the next uncompleted requirement and its regulatory reference.

### 4.2 "What Must I Do Next?" Wizard

A guided 3-step questionnaire that tailors compliance recommendations based on:

1. User's role (Developer, Consultant, Regulator, or Engineer).
2. Current project stage (Screening, Permitting, Injection, or MRV).
3. Regulatory pathway (KKS or WIPK).

The wizard generates a personalized action plan with timeline, pathway-specific requirements, and direct links to the relevant stage checklist.

### 4.3 Regulation Library

A searchable, filterable repository of all 7 regulations and standards, each displaying:

- Type badge (Perpres, Permen ESDM, or SNI/ISO).
- Full title and subtitle.
- Topic tags for rapid search filtering.
- Expandable detailed chapter/clause table of contents.
- Descriptive scope summary.

Filtering is available by regulation type (All, Perpres, Permen ESDM, SNI/ISO) and by free-text keyword search.

### 4.4 Stage Checklists (5 Stages)

Each of the five project stages contains grouped compliance checklists organized by regulatory source:

- **Stage 1: Screening & Pre-Feasibility** — Project type determination, preliminary geological assessment, stakeholder mapping, preliminary lifecycle risk screening.
- **Stage 2: Permitting & Licensing** — WIPK designation, Izin Eksplorasi, Izin Transportasi, Izin Operasi Penyimpanan.
- **Stage 3: Injection & Operations** — Well design/pre-injection, injection operations, surface infrastructure/maintenance.
- **Stage 4: MMV / MRV** — CO₂ quantification, monitoring plan implementation, reporting & verification.
- **Stage 5: Closure & Post-Closure** — Closure planning, closure execution, post-closure stewardship & liability transfer.

Each checklist item includes:

- A checkbox for marking completion (state saved locally in your browser — never sent to any server).
- The specific regulatory reference (e.g., "ISO 27914 Clause 7.4" or "Perpres 14/2024 BAB IX").
- A flag button for marking items as risk/attention items.
- Visual compliance ring showing stage-level completion percentage.

### 4.5 Regulatory Network Graph

An interactive force-directed network visualization showing the relationships between all 7 regulations and standards:

- **Nodes (circles)** represent individual regulations or standards. Node size is proportional to the breadth of requirements covered (e.g., Perpres 14/2024 and ISO 27914 are the largest).
- **Edges (lines)** represent shared topical requirements or implementation relationships. Line thickness corresponds to the strength of the relationship.
- **Color coding** — Gold for Perpres, Blue for Permen ESDM, Purple for SNI/ISO.
- **Interactivity** — Hover to highlight connected nodes and edge labels. Click a node to display its coverage topics and list of connected regulations with shared requirement areas.
- **Controls** — Reset View and Toggle Labels buttons.

### 4.6 Risk Flags & Compliance Gaps

Automated and manual risk detection:

- **Manually Flagged Items** — Items explicitly flagged by the user via the flag button on any checklist item.
- **Auto-Detected Compliance Gaps** — Items in earlier stages that remain unchecked while later stages show progress, indicating potentially skipped requirements.

### 4.7 Compliance Report Export

Generates a downloadable plain-text compliance report containing:

- All checklist items with their completion status (checked, flagged, or incomplete).
- Per-stage compliance percentages.
- Overall compliance summary.
- Regulatory references for every item.
- Program version and developer attribution.

---

## 5. Repository Structure

```
├── ccs_compliance_app.html   # Main application (single self-contained file)
├── README.md                 # This file
└── LICENSE                   # License terms
```

The entire application is contained within `ccs_compliance_app.html`. There is no build process, no `node_modules`, no configuration files, and no external assets to manage beyond the single HTML file.

---

## 6. Technical Specifications

| Attribute | Detail |
|---|---|
| **File Format** | Single HTML file (self-contained, no build step) |
| **Dependencies** | None — all CSS, JS, and fonts are inline or loaded via CDN |
| **External Fonts** | DM Sans, DM Serif Display, JetBrains Mono (Google Fonts CDN) |
| **Data Storage** | Browser `localStorage` — user data stays private on each device and persists across sessions |
| **Hosting** | GitHub Pages, any static web server, or direct local file open |
| **Browser Support** | All modern browsers (Chrome, Firefox, Edge, Safari) |
| **Responsive Design** | Adaptive layout for desktop, tablet, and mobile (breakpoint at 860px) |
| **Total Checklist Items** | 75+ compliance requirements across 5 stages |
| **File Size** | Approximately 90 KB (single file) |

---

## 7. Getting Started

### 7.1 Option A — Use Online (GitHub Pages)

No installation needed. Open the live application directly in your browser:

> **[https://utomo-pratama.github.io/ccs-compliance-app/index.html]()** 
>

### 7.2 Option B — Clone the Repository

```bash
git clone https://github.com/Yutomo-pratama/ccs-compliance-app.git
cd ccs-compliance-app
```

Then open `ccs_compliance_app.html` in any modern browser. No build tools, package managers, or local servers are required.

### 7.3 Option C — Download Only

1. Click the green **Code** button on the repository page and select **Download ZIP**.
2. Extract the archive.
3. Open `ccs_compliance_app.html` in your browser.

### 7.4 Usage Instructions

1. **Start at the Dashboard** — Review the overall compliance status and stage pipeline.
2. **Use the Wizard** — Click "What Must I Do Next?" to receive personalized guidance based on your role, project stage, and regulatory pathway.
3. **Track Compliance** — Navigate to each stage in the sidebar and check off completed requirements.
4. **Explore Regulations** — Use the Regulation Library to search and browse the full chapter structure of each regulation or standard.
5. **Visualize Relationships** — Open the Regulatory Network page to explore how regulations and standards relate to each other.
6. **Monitor Risks** — Check the Risk Flags page for auto-detected compliance gaps and manually flagged items.
7. **Export Reports** — Click "Export Report" in the header to download a compliance summary.

### 7.5 Data Persistence

All checklist progress (checked items and flagged items) is saved automatically to the browser's `localStorage`. This means:

- Your data stays **private** — it is never transmitted to any server, including GitHub.
- Progress **persists** across browser sessions on the same device and browser profile.
- **Clearing** browser data, switching to a different browser, or using a different device will start with a fresh state.
- If you access the application via GitHub Pages, your data is tied to that specific URL origin.

---

## 8. Version History

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2025 | Initial release. Includes 7 regulations/standards, 5-stage compliance checklists, regulation library, guided wizard, regulatory network graph, risk flags, and compliance report export. |

---

## 9. Disclaimer

This application is provided **"as is"** as a compliance tracking and reference tool only. It does not constitute legal or regulatory advice. Users are responsible for independently verifying all regulatory requirements with the relevant Indonesian authorities (Kementerian ESDM, SKK Migas, BPMA, BSN) and their own legal counsel.

The ISO/SNI clause references included in this application are based on the clause structures of the published standards (ISO 27914:2017, ISO/TR 27915:2017, ISO/TR 27918:2018, ISO/TR 27923:2022) as prepared by ISO/TC 265. Users should consult the full text of each standard for complete requirements. This application does not reproduce or distribute any copyrighted ISO content.

The developer and contributors make no warranty regarding the completeness, accuracy, or timeliness of the regulatory data presented. Regulations may be amended, superseded, or reinterpreted by the relevant authorities at any time.

---

## 10. License and Attribution

© 2024–2026 Utomo Pratama. All rights reserved.

Developed by **Utomo Pratama** — CCS Lab, LEMIGAS.

This project is made publicly available on GitHub for educational, research, and professional reference purposes. Please see the [LICENSE](LICENSE) file in this repository for full terms of use.

---

## 11. Contributing

Contributions, suggestions, and bug reports are welcome. If you would like to contribute:

1. **Report Issues** — Open an [Issue](../../issues) on this repository to report bugs, inaccuracies in regulatory references, or feature requests.
2. **Submit Pull Requests** — Fork the repository, make your changes, and submit a Pull Request with a clear description of what was changed and why.
3. **Regulatory Updates** — If you are aware of amendments or new regulations affecting CCS in Indonesia, please open an Issue so the checklist data can be updated accordingly.

---

## 12. Contact

For questions, feedback, or collaboration inquiries, please use one of the following channels:

- **GitHub Issues** — Open an [Issue](../../issues) on this repository (preferred for bug reports and feature requests).
- **Email** — utomo.pratama@gmail.com
