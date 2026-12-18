# PRISM: PREDICTIVE RADIOLOGY INTELLIGENCE & SCREENING MODEL

## A Real-Time CT/MRI DICOM Streaming System with Automated Anomaly Screening and AI-Assisted Radiology Report Drafting

**Final Project Report (Major Project)**

---

> **HOW TO USE THIS FILE**
> - Text in **[SQUARE BRACKETS]** is something only you can fill in (names, USN, college, guide, dates, your own measured numbers).
> - Lines starting with **📷 [INSERT FIGURE …]** or **📊 [INSERT TABLE …]** tell you exactly where to paste a screenshot or diagram. A short note says what the image should show and where to get it.
> - Everything written as a *result* comes from your repository documentation, test suite and stored logs. Where a number is not in the repo, a placeholder is left instead of an invented value. Do not remove the "Not yet achieved" sections; they make the report credible.
> - Written in original wording. Still run the final .docx through your college's plagiarism checker (Turnitin / Urkund / DrillBit) and keep quoted standards and references properly cited.
> - Suggested formatting for 40–50 pages: Times New Roman 12 pt, 1.5 line spacing, 1-inch margins, figure captions below figures, table captions above tables. Chapter headings 16 pt bold.

---

# FRONT MATTER

## Title Page

**PRISM: Predictive Radiology Intelligence & Screening Model**

*A project report submitted in partial fulfilment of the requirements for the award of the degree of*
**Bachelor of Engineering in [Branch / Department]**

Submitted by:

| Name | USN / Roll No. |
|---|---|
| [Student 1 – Gunanidhi M S] | [USN] |
| [Student 2] | [USN] |
| [Student 3] | [USN] |
| [Student 4] | [USN] |

Under the guidance of: **[Guide name, designation]**

Department of [Department], [College name], [University name]
Academic year [2025–2026 / 2026–2027]

📷 [INSERT: College logo at the top of the title page.]

## Certificate

This is to certify that the project entitled **"PRISM: Predictive Radiology Intelligence & Screening Model"** is a bonafide work carried out by [names and USNs] in partial fulfilment of the requirements for the award of the degree of Bachelor of Engineering in [Branch] of [University] during the academic year [year]. The report has been approved as it satisfies the academic requirements with respect to project work prescribed for the degree.

Signature of Guide: ________  Signature of HOD: ________  Signature of Principal: ________

External viva — Examiner 1: ________  Examiner 2: ________

## Declaration

We, the undersigned students of [Department], [College], hereby declare that the project work entitled "PRISM: Predictive Radiology Intelligence & Screening Model" has been carried out by us under the guidance of [Guide] and has not been submitted, in part or in full, to any other university or institution for the award of any degree or diploma. Third-party tools, datasets and published work that we used are acknowledged in the text and in the reference list.

Place: [ ]  Date: [ ]  Signatures: [ ]

## Acknowledgement

[Write 1–2 short paragraphs: thank your guide, HOD, principal, the lab staff, the teammates in the paired sub-teams, any radiologist or doctor who gave informal advice, and family. Keep it sincere and brief.]

## Abstract

Computed Tomography (CT) scanners produce hundreds of slices within seconds, but the diagnostic workflow downstream is still sequential: the scan is acquired, reconstructed, stored in a PACS archive, queued, and only then examined by a radiologist. In busy emergency settings this means that an urgent abnormality can wait in a queue while the patient has already left the scanner. This project presents **PRISM (Predictive Radiology Intelligence & Screening Model)**, a modular, locally deployable software system that attaches to the DICOM output of an imaging modality, screens every slice while the scan is still being transferred, assembles the slices into a volume, performs multi-organ 3D analysis, and drafts a structured radiology report that a radiologist can edit and digitally sign.

PRISM is organised as three loosely coupled phases connected by frozen JSON contracts. **Phase 1** is a DICOM C-STORE receiver and a disease-agnostic, CPU-only statistical triage engine. It converts pixel data to Hounsfield Units, builds a body mask, suppresses expected anatomy, estimates a robust baseline from the trimmed (P5–P95) intensity distribution, and flags regions that satisfy at least two of four independent outlier tests. Findings are streamed over WebSockets to a React viewer with measured per-slice processing times of 20–45 ms. **Phase 2** assembles the slices into a spatially ordered volume, runs TotalSegmentator for 104-structure organ segmentation, computes patient-adaptive per-organ statistical baselines, clusters Phase 1 seeds in 3D (Path A), performs an independent organ-wide sweep (Path B), merges both by 3D IoU, applies a rule-based suppression cascade, and fuses confidence into an emergency score and a routing gate. **Phase 3** converts the structured findings into a four-section report (Indication, Technique, Findings, Impression) with a deterministic template engine; a locally hosted `llama3.2:3b` model (served through Ollama) is allowed to improve phrasing only, and a regular-expression validator rejects any LLM output that alters a number or invents one. A report studio supports in-place editing, digital signature, lock-on-sign, revisions and PDF export.

The system was developed by a four-person team split into two pairs, working against a frozen interface contract. The software test suite documents 176 passing tests across Phase 1 and Phase 2 packages with no regression, and 88 passing tests in the Phase 3 suite. **What has not been achieved** is equally important: PRISM has not undergone clinical verification by radiologists, no sensitivity/specificity has been measured against expert-labelled ground truth, the machine-learning false-positive-reduction stage is still a roadmap item, and the draft report currently lists every segmented organ instead of prioritising what is relevant to the clinical question. The proposed remedy — capturing a preliminary patient history and the referring doctor's first impression at order time and using it to focus the report — is described as future work. PRISM is therefore presented as a research-grade decision-support prototype, not a diagnostic device. It should also be noted that PRISM uses pretrained AI models (TotalSegmentator for segmentation and a small local language model for phrasing) but trains none; its abnormality detection is based on classical statistics and rules rather than on networks trained with labelled abnormalities, which distinguishes it from commercial deep-learning triage products such as Qure.ai qER.

**Keywords:** DICOM, CT triage, Hounsfield Units, statistical outlier detection, TotalSegmentator, nnU-Net, false-positive reduction, report generation, large language model, Ollama, human-in-the-loop radiology.

## Table of Contents

[Generate automatically in Word: Insert → References → Table of Contents, after applying Heading 1 / Heading 2 styles to the chapter and section headings below.]

## List of Figures / List of Tables

[Generate in Word from the captions: References → Insert Table of Figures.]

## List of Abbreviations

| Abbreviation | Meaning |
|---|---|
| AE | Application Entity (DICOM) |
| AI | Artificial Intelligence |
| API | Application Programming Interface |
| AUROC | Area Under the Receiver Operating Characteristic curve |
| CAD | Computer-Aided Detection / Diagnosis |
| CT | Computed Tomography |
| DICOM | Digital Imaging and Communications in Medicine |
| FOV | Field of View |
| FPR | False Positive Reduction |
| FROC | Free-response ROC |
| GPU | Graphics Processing Unit |
| HU | Hounsfield Unit |
| IoU | Intersection over Union |
| LLM | Large Language Model |
| MAD | Median Absolute Deviation |
| MRI | Magnetic Resonance Imaging |
| NIfTI | Neuroimaging Informatics Technology Initiative file format |
| PACS | Picture Archiving and Communication System |
| RIS | Radiology Information System |
| SCP | Service Class Provider |
| SDG | Sustainable Development Goal |
| TTFF | Time-to-First-Finding |
| UID | Unique Identifier |

---

# CHAPTER 1: INTRODUCTION

## 1.1 Background

Medical imaging has become the backbone of modern diagnosis. Among the available modalities, Computed Tomography is the workhorse of emergency and trauma care because it is fast, widely available and produces a detailed cross-sectional description of bone, air, fluid and soft tissue. A contemporary multi-detector scanner can acquire a chest, abdomen and pelvis in a few seconds and reconstruct several hundred thin slices. The speed of acquisition, however, has moved the bottleneck. The limiting step is no longer image formation; it is *interpretation*. A radiologist must still scroll through the whole stack, compare each organ against expected appearance, measure suspicious structures and dictate a report.

Images leave the scanner using the DICOM standard, which defines both a file format and a network protocol. Under the C-STORE service, the scanner opens a TCP association with a receiving node and pushes the slices one by one. In most hospitals that receiver is a PACS archive, and no analysis happens until the study is complete and stored. This design is robust and standards-compliant, but it treats a live data stream as a static document.

## 1.2 Problem Statement

Three related problems motivate this work.

1. **Queueing delay.** Studies are normally reviewed in the order they are completed or according to a coarse priority flag. A life-threatening finding such as an intracranial haemorrhage or a large pneumothorax may be buried in the queue behind routine examinations even though the abnormal slices were available seconds after the scan began.
2. **Volume-based AI waits for the whole study.** Most published AI tools expect a complete reconstructed volume before inference starts. This adds latency and prevents any use of the time during which the scan is still being transmitted.
3. **Report production is manual and repetitive.** For normal organs, a report is largely templated text. For abnormal organs, the radiologist must still extract numerical measurements (size, volume, density) by hand. Automating the repetitive part, while leaving judgement to the clinician, can save time without removing accountability.

The project therefore asks: *can a software layer, placed beside an existing DICOM workflow, (a) raise an early statistical warning during acquisition, (b) confirm and localise findings in 3D using organ segmentation, and (c) prepare an editable, numerically faithful draft report — all without making autonomous diagnoses?*

## 1.3 Motivation

The principal motivation is to shorten the **Time-to-First-Finding (TTFF)**, defined here as the time between the first abnormal slice leaving the scanner and the moment a human reviewer is shown a highlighted finding. Secondary motivations include: reducing repetitive transcription of measurements into reports; making the analysis disease-agnostic so that unexpected conditions can still surface; keeping all patient data on local hardware (no cloud upload); and demonstrating that a useful system can run on commodity hardware, including a laptop with a 4 GB GPU or, for the first phase, a CPU alone.

## 1.4 Objectives

The objectives of the project, stated so that each can be checked at the end of the report, are:

1. To build a DICOM C-STORE receiver that accepts a live slice stream, tolerates out-of-order and delayed slices, and preserves the spatial metadata needed for 3D reconstruction.
2. To design a disease-agnostic statistical screening engine whose per-slice processing time stays below 50 ms on a CPU.
3. To stream screening results to a browser viewer in real time with bounding boxes, confidence and an emergency score.
4. To assemble the slices into a correctly ordered and spaced 3D volume and run multi-organ segmentation on it automatically.
5. To combine slice-level evidence (Path A) and organ-wide 3D evidence (Path B) into corroborated findings, suppress known benign patterns, and assign a transparent routing gate.
6. To generate a structured four-section report that never alters or invents numbers, using a deterministic template with an optional, validated LLM phrasing pass.
7. To provide a human-in-the-loop report studio: edit, sign, lock, revise and export to PDF.
8. To define frozen data contracts so that sub-teams could work in parallel without integration failures.
9. To document honestly what has and has not been validated.

## 1.5 Scope and Boundaries

**In scope:** DICOM ingestion; CT screening and volumetric analysis; draft report generation; viewer and report studio; local deployment on Windows, Linux and macOS; automated tests.

**Out of scope (and explicitly not claimed):** autonomous diagnosis; regulatory approval; prospective clinical trials; replacement of a radiologist; cloud or multi-site deployment. MRI is supported at the ingestion level (the `Modality` tag is captured and used for CT/MR routing), but the screening statistics, thresholds and reference ranges were designed and tested for CT.

## 1.6 Sustainable Development Goal Alignment

The work primarily supports **SDG 3 – Good Health and Well-being**, by aiming to bring earlier attention to urgent findings and to reduce clerical load on clinicians. It also supports **SDG 9 – Industry, Innovation and Infrastructure**, since the system is an open-source, reproducible software pipeline built on public standards. A secondary link to **SDG 10 – Reduced Inequalities** exists because the first stage needs no GPU and no paid licence, which makes it feasible for resource-limited hospitals.

📷 [INSERT FIGURE 1.1: SDG 3 and SDG 9 icons side by side with a one-line "how PRISM contributes" under each. Download the official icons from the UN SDG website.]

## 1.7 Team Organisation

The four team members were divided into two pairs to work in parallel:

- **Team A (Phase 1):** DICOM ingestion, slice buffering, Hounsfield conversion, the 2D statistical triage engine, the WebSocket server and the live viewer.
- **Team B (Phase 3):** report generation — template engine, LLM refinement, validation, storage, the REST API and the report studio.
- **Phase 2 (segmentation and 3D analysis):** developed against a **frozen JSON contract** (`phase1_handoff.json`, `organ_statistics.json`, `findings_output.json` and a shared `Candidate` dataclass). Because the contract was fixed before any implementation, Phase 1 could produce and Phase 3 could consume data without waiting for Phase 2 to be finished.

[Add a table: member name — phase(s) worked on — modules owned. Ask each teammate for 3–4 bullet points of their own contribution.]

## 1.8 Organisation of the Report

Chapter 2 reviews related work. Chapter 3 analyses requirements and feasibility. Chapter 4 describes the overall design. Chapters 5, 6 and 7 describe the implementation of Phases 1, 2 and 3 respectively, and Chapter 8 covers the front-end, visualisation and deployment. Chapter 9 describes testing. Chapter 10 presents results and discussion, including what has *not* been achieved. Chapters 11–14 cover challenges, ethics, limitations and future enhancements, and Chapter 15 concludes.

---

# CHAPTER 2: LITERATURE REVIEW

## 2.1 Computed Tomography and the Hounsfield Scale

CT reconstructs tissue attenuation from X-ray projections. Attenuation is expressed on the Hounsfield scale introduced by Hounsfield (1973), in which distilled water is defined as 0 HU and air as approximately −1000 HU. Typical values are roughly −100 to −50 HU for fat, 0 to 20 HU for fluid, 30 to 60 HU for unenhanced soft tissue, and several hundred HU for cortical bone. Because the scale is a physical, scanner-independent quantity, the same numerical thresholds behave consistently across manufacturers once raw pixel values have been converted using the DICOM `RescaleSlope` and `RescaleIntercept` tags. This property is the basis of the HU-first design adopted throughout PRISM.

## 2.2 DICOM and Clinical Image Transport

DICOM (NEMA PS3) defines the information model of medical images and the network services that move them. In the C-STORE service, the sender is a Service Class User (SCU) and the receiver a Service Class Provider (SCP). Each object carries metadata such as `PatientID`, `StudyInstanceUID`, `SeriesInstanceUID`, `ImagePositionPatient`, `ImageOrientationPatient`, `PixelSpacing` and `SliceThickness`. Open-source libraries — pydicom for parsing and pynetdicom for networking — make it practical to implement an SCP in Python. A known subtlety, which affected this project, is that `InstanceNumber` (the acquisition counter) and the physical z-coordinate in `ImagePositionPatient` do not always agree; volumes built from the wrong one are subtly distorted.

## 2.3 Computer-Aided Detection in Radiology

Computer-aided detection systems have been studied for decades, with the most mature applications in lung-nodule detection, mammography and intracranial haemorrhage triage. Two recurring lessons are relevant here. First, sensitivity is easy to achieve with permissive thresholds but at the cost of many false positives, which erode reader trust and add review time; the community therefore evaluates detection using free-response ROC (FROC) analysis, reporting sensitivity at a fixed number of false positives per scan. Second, most systems are **pathology-specific**: a model trained to find one disease does not generalise to others and is sensitive to changes in scanner, kernel or protocol. PRISM Phase 1 takes the opposite design stance and looks for *statistical* abnormality rather than named disease, accepting lower specificity in exchange for generality and speed.

## 2.4 Robust Statistics for Outlier Detection

Classical z-scores assume the mean and standard deviation describe the "normal" population, but both are heavily influenced by the very outliers one wants to find. Robust alternatives use the median, the median absolute deviation (MAD; Rousseeuw & Croux, 1993), percentile bounds and the interquartile range (IQR). PRISM combines four such measures and requires agreement between at least two of them, a form of majority voting that reduces dependence on the assumptions of any single test. The baseline itself is calculated from a trimmed distribution (the 5th to 95th percentile), so a large abnormal region cannot distort its own reference.

## 2.5 Deep Learning for Medical Image Segmentation

The U-Net architecture (Ronneberger et al., 2015) established encoder–decoder networks with skip connections as the standard for biomedical segmentation. nnU-Net (Isensee et al., 2021) automated the configuration of such networks — patch size, normalisation, architecture depth — to the dataset, and became a de-facto baseline. TotalSegmentator (Wasserthal et al., 2023) is built on nnU-Net and provides pretrained segmentation of 104 anatomical structures in CT, distributed as an open-source command-line tool. It supplies the organ masks that make patient-adaptive, organ-level statistics possible in PRISM Phase 2. A recognised practical behaviour of whole-body segmentation models is that they attempt every label on every scan: if an organ is only marginally included in the field of view, a small fragment mask may still be produced. PRISM had to handle this explicitly (Section 6.9).

## 2.6 False-Positive Reduction

Candidate generators in CAD are typically followed by a second-stage classifier that estimates the probability that each candidate is real. Gradient-boosted trees (e.g., XGBoost; Chen & Guestrin, 2016) are a common choice when the inputs are tabular descriptors such as size, density, shape and location, because they train quickly on small datasets and are comparatively interpretable. Public annotated datasets — LIDC-IDRI for lung nodules (Armato et al., 2011), KiTS for kidney tumours (Heller et al.), and LiTS for liver lesions (Bilic et al., 2023) — allow such classifiers to be trained and evaluated without the developer making any independent clinical judgement, because the labels were produced by clinicians. PRISM's FPR stage is designed around this approach but is not yet trained (Chapter 14).

## 2.7 Language Models in Radiology Reporting

Large language models can produce fluent report text, and this is attractive because report writing is time-consuming. The principal risk is **hallucination**: an LLM can change a measurement, add an unsupported statement or invent an organ finding. In a clinical context this is unacceptable. A pragmatic mitigation is to keep the factual content outside the model — generated by deterministic code from structured data — and to use the language model only for a constrained rewrite whose output is machine-checked. This is the architecture PRISM adopts. For the model itself, locally hosted open-weight models served by Ollama avoid sending patient data to external services. The Llama 3 family (Grattafiori et al., 2024) includes small variants suitable for consumer GPUs; the team's original plan was a 7B-parameter model (Mistral 7B), which was replaced by `llama3.2:3b` after hardware testing showed that the larger model exceeded the 4 GB VRAM budget and slowed report generation (Section 7.5).

## 2.8 3D Surface Visualisation

Marching cubes (Lorensen & Cline, 1987) extracts a triangulated iso-surface from a scalar volume and remains the standard way to render organs or lesions as 3D meshes. An implementation is available in scikit-image (van der Walt et al., 2014), and the resulting meshes can be displayed in a browser with the Three.js WebGL library. This provides radiologists with an intuitive spatial view of a segmented organ and its candidate lesions.

## 2.9 Commercial Deep-Learning Triage: The Qure.ai qER Example

Qure.ai's qER is a representative commercial head-CT triage product. It is described by its maker and in its US FDA 510(k) clearance (K200921) as a deep-learning software device trained to detect specific findings such as intracranial haemorrhage, midline shift, mass effect and cranial fractures. The company reports validation against radiologist findings on a very large collection of head CT scans (over 300,000 according to its published material). In such a product, a separate network is trained end to end with expert labels for each target finding, and its sensitivity and specificity are measured against radiologist reads before clearance.

PRISM's detection works differently. Its detection path consists of HU density windowing, slice-level robust statistics, 3D clustering, per-organ statistical baselines and a rule-based suppression cascade. This is classical image processing and statistics, placed on top of a pretrained segmentation network. **Nothing in PRISM's detection path is trained on labelled abnormalities.** Consequently PRISM can say that a region is statistically unusual for that organ in that patient, but it cannot say what the abnormality is, and its detection accuracy has not been measured. The table below makes the difference explicit.

| Aspect | Qure.ai qER (commercial, deep learning) | PRISM (this project) |
|---|---|---|
| Detection method | Networks trained end to end per finding | Statistics and rules on HU, organ masks from a pretrained network |
| Training data | Large expert-labelled head CT datasets | None; no model was trained |
| Output | Named findings (e.g., haemorrhage, midline shift) | "Statistically unusual region" with location, size, density, score |
| Body coverage | Head CT (product-specific) | Any CT region in principle; tested mainly on abdomen-pelvis |
| Validation | Against radiologist reads; FDA-cleared | No clinical validation |
| Report | Triage flags / worklist prioritisation | Full draft report with human sign-off |
| Deployment | Commercial, cloud or on-premise | Open-source, local, commodity hardware |

This comparison defines PRISM's honest position: it is an **engineering framework** (streaming ingestion, 3D organ-aware analysis, traceable reporting and sign-off) into which trained detectors of the qER type could later be plugged. It is not a competitor to a validated deep-learning detector.

## 2.10 Comparison and Research Gap

| Aspect | Typical existing tools | PRISM |
|---|---|---|
| When analysis starts | After study is complete and stored | While slices are still arriving |
| Detection target | Specific disease | Statistical abnormality (disease-agnostic) in Phase 1; organ-level outliers in Phase 2 |
| Hardware for first-stage screening | Often GPU | CPU only |
| Report content | Often detection overlay only | Four-section structured report with traceable numbers |
| LLM use | Free generation, risk of hallucination | Template first, LLM phrasing only, validator with rollback |
| Deployment | Vendor-specific or cloud | Local, open-source, cross-platform |

**Gap addressed:** there is little open, locally deployable work that combines slice-level streaming screening, 3D organ-aware confirmation and a numerically verified draft report in one pipeline with a human sign-off step. PRISM is an engineering integration of these ideas; its novelty lies in the combination and in the safety design, not in a new learning algorithm.

📊 [INSERT TABLE 2.1: put the comparison table above into Word as a formatted table.]


---

# CHAPTER 3: SYSTEM ANALYSIS AND REQUIREMENTS

## 3.1 Stakeholders

| Stakeholder | Need |
|---|---|
| Radiologist | Early warning, clear localisation, editable draft, final authority over the report |
| Referring clinician | Fast, readable report that answers the clinical question |
| Radiographer / technologist | A receiver that does not disturb the scanner workflow |
| Hospital IT | Local deployment, standard protocols, no external data transfer |
| Project team / evaluators | Reproducible install, modular code, tests, documentation |

## 3.2 Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Accept DICOM C-STORE associations on a configurable port and store received slices. |
| FR-2 | Reorder slices that arrive out of sequence and recover from dropped slices without stalling. |
| FR-3 | Convert pixel data to HU using the slope/intercept tags and remove scanner padding. |
| FR-4 | Screen each slice and return findings with bounding box, confidence, severity and an action level. |
| FR-5 | Push results to the browser in real time and draw overlays on the slice. |
| FR-6 | Build a z-ordered volume using the true spatial coordinate and compute spacing from slice positions. |
| FR-7 | Trigger segmentation exactly once per series when the transfer is complete. |
| FR-8 | Compute per-organ, patient-specific baselines and detect the scan's body region. |
| FR-9 | Produce candidate findings by two independent paths and merge them. |
| FR-10 | Suppress known benign or non-persistent patterns while keeping an audit reason. |
| FR-11 | Generate a four-section report whose numbers are traceable to the data. |
| FR-12 | Let the radiologist edit, sign, lock, revise and export the report. |
| FR-13 | Archive each patient's data and support consecutive patients without a restart. |
| FR-14 | Capture a clinical indication (from DICOM or typed by the user). |

## 3.3 Non-Functional Requirements

- **Latency:** Phase 1 target below 50 ms per slice on a commodity CPU.
- **Throughput:** viewer refresh of 20 frames per second or better.
- **Safety:** the system must never present itself as a diagnosis; all factual numbers must be traceable; a human must sign.
- **Privacy:** all processing on the local machine; model served locally.
- **Portability:** Windows, Linux and macOS with automatic CUDA / Apple MPS / CPU selection.
- **Robustness:** no deadlocks when patients change; one-shot Phase 2 trigger; graceful shutdown that frees ports.
- **Maintainability:** modular packages; typed schemas; automated tests.
- **Resource fit:** the reporting model has to fit in 4 GB of GPU memory.

## 3.4 Hardware and Software Requirements

| Item | Minimum used / recommended |
|---|---|
| Operating system | Windows 10/11, Ubuntu/Debian Linux, macOS |
| Python | 3.10 or newer (project badge states 3.10+; installer accepts 3.9+) |
| GPU (Phase 2 and LLM) | NVIDIA GPU with CUDA recommended; 4 GB VRAM sufficient for `llama3.2:3b`; CPU fallback available |
| Phase 1 | CPU only |
| Node.js | For the React front-end (Vite) |
| Ollama | For local LLM serving |
| Network ports | 11112 (DICOM), 8001 (WebSocket / control API), 8005 (reporting API), 5173 (front-end), 11434 (Ollama) |

📷 [INSERT FIGURE 3.1: Screenshot of your own machine specification (Task Manager → Performance, showing CPU/GPU/RAM) used for the measurements in Chapter 10. Add a line giving CPU model, RAM, and GPU model.]

## 3.5 Feasibility Study

**Technical:** all components are mature open-source libraries (pynetdicom, NumPy/SciPy, FastAPI, React, TotalSegmentator, Ollama). The principal risk — real-time speed — was addressed by restricting Phase 1 to vectorised array operations and by sub-sampling for percentile calculations.

**Economic:** no licence cost. Hardware is a standard developer laptop or workstation.

**Operational:** the system attaches to the DICOM network as an additional destination and does not require changes to the scanner; the radiologist continues to use existing viewing tools.

**Legal / ethical:** the project is a research prototype; no real patient data was used for clinical conclusions (Chapter 12).

## 3.6 Development Methodology

The team used an incremental, package-based approach. Phase 2 was subdivided into nine numbered work packages (0–8), each with an explicit acceptance checklist and a set of unit tests that had to pass before the next package began. This gave a clear definition of "done" and prevented later work from silently breaking earlier modules. Contract-first development (Package 0: schemas frozen before code) was the key decision that allowed two sub-teams to work independently.

📷 [INSERT FIGURE 3.2: A simple Gantt-style timeline of the project (requirement study → Phase 1 → contracts → Phase 2 packages → Phase 3 → integration → report enrichment → testing). Dates can be taken from your commit history: run `git log --date=short --pretty="%ad %s"` in the repository.]

---

# CHAPTER 4: SYSTEM DESIGN

## 4.1 Design Principles

1. **Separate triage from diagnosis.** Phase 1 answers only: Is this slice statistically normal? Where is the abnormality? How urgent does it look? It never names a disease.
2. **Contract-first integration.** Phases exchange frozen JSON structures.
3. **Source-of-truth discipline.** Numbers originate in measurement code and are never regenerated by a language model.
4. **Human in the loop.** Every report is a draft until a radiologist signs it.
5. **Fail safe.** Where the system is unsure (unverified orientation, unassigned lesion, low coverage), it reports less rather than guessing.
6. **Local first.** No patient data leaves the machine.

## 4.2 High-Level Architecture

```
CT/MR scanner  ──DICOM C-STORE──►  PHASE 1  (ingestion + 2D screening, CPU)
                                       │  per-slice JSON over WebSocket ──► React live viewer
                                       │
                                       └─ Volume Accumulator (z-ordered HU volume + per-slice findings)
                                                   │  phase1_handoff.json
                                                   ▼
                                          PHASE 2  (3D analysis)
                          TotalSegmentator → organ baselines → Path A / Path B
                          → IoU merge → suppression cascade → scoring and gate
                                                   │  findings_output.json
                                                   ▼
                                          PHASE 3  (reporting)
                          Template engine → LLM phrasing (llama3.2:3b) → validator
                                                   │
                                                   ▼
                          Report studio: edit · sign · lock · PDF · archive
```

📷 [INSERT FIGURE 4.1: Redraw the diagram above as a clean block diagram (draw.io / PowerPoint). Use three coloured bands for the three phases, and show the two JSON contracts as labelled arrows between bands.]

## 4.3 End-to-End Data Flow

1. The scanner (or the replay utility used in testing) opens a DICOM association with PRISM on port 11112.
2. `dicom_listener.py` decodes pixel data and header tags and pushes a slice record into the reorder buffer.
3. `slice_buffer.py` releases slices in order, with a watchdog and gap detection.
4. `hu_transform.py` converts pixel values to HU and trims scanner padding.
5. `triage_screen.py` runs the ten-step statistical engine and returns a result object.
6. `pipeline.py` simultaneously (a) pushes the result to the WebSocket server and (b) adds the HU slice and its findings to the volume accumulator.
7. When the association is released (or the stream stalls for 15 s) and at least 20 slices exist, the accumulator exports the volume once and Phase 2 starts as a separate process.
8. Phase 2 writes `findings.json`; Phase 3 receives it by HTTP and returns a report; the browser navigates to the draft editor.

📷 [INSERT FIGURE 4.2: Sequence diagram (UML) of the above eight steps with the components as lifelines: Scanner, DICOM Listener, Slice Buffer, Triage Engine, Accumulator, WebSocket Server, Viewer, Phase 2, Phase 3.]

## 4.4 Interface Contracts (Frozen Schemas)

| Schema | Purpose |
|---|---|
| `phase1_handoff.json` | Everything Phase 2 needs from Phase 1: volume location, spacing, metadata and slice-level findings |
| `organ_statistics.json` | One statistical baseline per segmented organ label |
| `findings_output.json` | Final list of surviving candidates and organs handed to Phase 3 |
| `candidate.py` | Shared `Candidate`, `ShapeFeatures`, `DensityHU` dataclasses |

The `Candidate` dataclass annotates each field with the lifecycle stage that is allowed to write it — creation, merge, filter or score. This rule was enforced in tests: for example, the merge stage is tested to confirm that it does **not** touch `fused_confidence`, `gate` or `emergency_score`.

📊 [INSERT TABLE 4.1: Table of the main `Candidate` fields: candidate_id, centroid_3d, bbox_3d, organ_label, organ_local_zscore, organ_overlap_fraction, density_hu, shape (sphericity, margin_curvature_variance), phase1_confidence, corroborated, suppressed, suppression_reason, fused_confidence, emergency_score, gate. Open `schemas/candidate.py` and copy field names and types.]

## 4.5 Technology Stack

| Layer | Technology | Reason for selection |
|---|---|---|
| DICOM networking | pydicom, pynetdicom | Standards-compliant SCP in Python |
| Numerics | NumPy, SciPy (`ndimage`) | Vectorised operations, connected components, distance transforms |
| Segmentation | TotalSegmentator (nnU-Net based), PyTorch | Pretrained 104-structure CT model |
| Real-time transport | FastAPI + asyncio WebSocket | Push instead of poll |
| Reporting service | FastAPI (port 8005) | Typed REST API with Swagger |
| Language model | Ollama + `llama3.2:3b` | Local, small, fits 4 GB VRAM |
| Front-end | React 18, Vite, TypeScript/JSX, HTML5 canvas | 20+ fps rendering |
| 3D view | scikit-image marching cubes + Three.js | Surface meshes in the browser |
| Storage | JSON files, ZIP archives | Simple, auditable, DB-ready abstraction |
| Model training | None performed (Kaggle dual-GPU nnU-Net training was planned, not executed) | See Section 6.11 and Chapter 14 |

## 4.5.1 Where AI Is, and Is Not, Used in PRISM

Because the word "AI" is easily over-claimed, the role of each component is stated precisely.

| Component | Technique | Is it AI / machine learning? | Was it trained by the team? |
|---|---|---|---|
| Phase 1 slice screening | HU thresholds, robust statistics, morphology, connected components | No (classical image processing and statistics) | Not applicable |
| Phase 2 organ segmentation | TotalSegmentator (nnU-Net ensemble) | Yes, deep learning | No, used pretrained in inference mode |
| Phase 2 candidate detection (Path A, Path B) | Clustering, per-organ statistical outliers | No | Not applicable |
| Phase 2 suppression, scoring and gate | Hand-written rules and formulas | No | Not applicable |
| Phase 3 report content | Deterministic template engine | No | Not applicable |
| Phase 3 phrasing | `llama3.2:3b` via Ollama | Yes, large language model | No, used pretrained; its output was not accepted in stored runs (Section 10.1.6) |
| False-positive reduction | XGBoost / LightGBM | Would be machine learning | Not built yet |

In summary, PRISM **uses** two pretrained AI models (one for segmentation, one for phrasing) but **trains** none, and its abnormality detection is entirely non-learned. It is therefore accurate to describe PRISM as a *pipeline that integrates pretrained AI components with classical image analysis*, and inaccurate to describe it as a *deep-learning detection system*.

## 4.6 Configuration

Configuration is read from a root `.env` file that the start-up script creates if it is missing. The significant parameters are the DICOM and WebSocket ports, the Phase 3 URL and port, the Ollama host and model, a low sampling temperature (0.2) for clinical determinism, a request timeout, an auto-pull flag for the model, a `SKIP_LLM` switch that forces template-only output, and the report storage directory.

📊 [INSERT TABLE 4.2: Table of the .env variables with default values and one-line purpose each (copy from Section 11 of README.md).]

## 4.7 Deployment View

One-click installers (`install_prism.ps1`, `install_prism.sh`) create a virtual environment, detect the compute back-end (CUDA, Apple MPS or CPU), install dependencies for all phases, install Ollama if absent, pull the model and run `npm install`. Start-up scripts (`start_prism.ps1`, `start_prism.sh`) check that Ollama is healthy, start the services, record process IDs in `.prism_pids.json` and open the browser. A beacon sent when the browser tab is closed calls a shutdown endpoint that terminates all processes and releases the ports.

📷 [INSERT FIGURE 4.3: Screenshot of the terminal while running the start script, showing all services starting and ports opened.]

---

# CHAPTER 5: IMPLEMENTATION — PHASE 1 (REAL-TIME INGESTION AND 2D SCREENING)

## 5.1 Purpose and Design Choices

Phase 1 acts as the front gate. Its design choices are deliberate and each answers a likely examiner question.

- **No deep learning in Phase 1.** Pathology-specific networks need GPUs, are brittle against new scanner kernels and metal artefacts, and only find what they were trained to find. Statistical outlier screening works on a CPU in milliseconds and can flag *unknown* abnormalities.
- **No organ segmentation in Phase 1.** Two-dimensional segmentation is unreliable, and three-dimensional segmentation needs the entire scan. Skipping it lets a slice be processed as soon as it arrives.
- **Hounsfield Units as the common currency.** Raw pixel integers are scanner-specific; HU values are physical and comparable.
- **Slice-by-slice processing.** It avoids holding a full 3D matrix in memory during acquisition.
- **Asynchronous, queue-based pipeline.** Network I/O is irregular; mathematical processing is fast. Queues decouple them.
- **WebSockets rather than REST polling.** The server pushes each result immediately and avoids repeated HTTP overhead.

## 5.2 DICOM Listener

`dicom_listener.py` creates a pynetdicom Application Entity that listens on port 11112 and handles the C-STORE event. For each slice it extracts pixel data and the tags needed later: `InstanceNumber`, `RescaleSlope`, `RescaleIntercept`, patient demographics (ID, name, age, sex) and the volumetric tags `SeriesInstanceUID`, `StudyInstanceUID`, `PixelSpacing`, `SliceThickness`, `ImagePositionPatient`, `ImageOrientationPatient` and `Modality`. All tags have safe defaults when absent. Later enrichment (Chapter 7) added technique and clinical tags such as scanner model, kVp, convolution kernel, contrast agent, route and volume, patient position, referring physician, accession number and *reason for study / requested procedure*. The listener also keeps thread-safe association counters, so the pipeline can tell when every sender has finished.

📷 [INSERT FIGURE 5.1: Screenshot of listener log lines showing an association opening, slices received and the association released.]

## 5.3 Slice Reorder Buffer

Slices can arrive out of order when several threads or connections are used. `slice_buffer.py` stores them in an ordered dictionary protected by a lock and releases them in sequence by `InstanceNumber`. Two safeguards prevent stalls: a timeout watchdog, and gap detection, which drops a missing slice once later slices have continued to arrive. The sequence pointer resets automatically when a new series starts. (The *final* volume ordering is done later by physical z position, not by instance number.)

## 5.4 Hounsfield Transformation

`hu_transform.py` applies `HU = pixel × slope + intercept` in a vectorised form. Hard clipping is deliberately disabled at this stage so that padding values such as −3024 HU are preserved and can be recognised; an `auto_crop` routine then removes artificial padding before analysis.

## 5.5 The Ten-Step Statistical Triage Engine

The engine in `triage_screen.py` (with helper modules for configuration, statistics, suppression and interpretation) processes a 2D HU array in ten stages.

**Step 0 – Quality gate.** Rejects arrays of the wrong dimensionality, with values outside −2000 to +5000 HU, or with too few body pixels. One corrupted packet could otherwise ruin the baseline and trigger a flood of false alerts.

**Step 1 – Body mask.** Threshold at HU > −600; apply binary opening, closing and hole-filling to solidify internal cavities such as the lungs; dilate by 15 pixels using a Euclidean distance transform so subcutaneous fat is included. This prevents the statistics from being dominated by room air and the scanner table.

**Step 2 – Scan type and body region.** The 99th percentile of soft-tissue intensity separates contrast-enhanced from non-contrast scans. Tissue fractions (for example a lung fraction above 25 %) identify chest, head, abdomen and other regions. This matters because enhanced blood in a contrast study looks like acute haemorrhage in a non-contrast study.

**Step 3 – Expected-anatomy suppression (the "search mask").** Anatomy that is normally extreme should not be reported. An adaptive bone threshold, `max(body P99, 350 HU)`, is applied after three morphological dilations to capture partial-volume edges. Region-specific rules follow. In the chest, large bilateral lung fields and small central airways are suppressed while unusual-density air remains available for pneumothorax detection. In the abdomen only compact, moderate-density gas pockets are suppressed, so that pathological free air is preserved. For the head, the skull is eroded more deeply and CSF spaces are suppressed. Neck and pelvis have dedicated airway and gas rules, and a universal clean-up removes residual background air.

**Step 4 – Adaptive statistical baseline.** Pixels in the search mask are sub-sampled (every fourth pixel) for speed. Percentiles from P0.5 to P99.5 are computed, and the mean and standard deviation are calculated from the **trimmed P5–P95** distribution only. Median, MAD, IQR and percentiles are also stored. A large bleed therefore cannot move its own reference.

**Steps 5–6 – Outlier tests, connected components and local validation.** For every pixel, four independent measures are evaluated: z-score, MAD-score, percentile and IQR. A pixel is accepted only if it satisfies **at least two of the four**. Connected-component analysis groups accepted pixels into candidate regions. Each region is then validated against both global statistics and a **local neighbourhood that excludes the region itself**.

**Step 7 – Geometric filtering.** Components with aspect ratio above 6, solidity below 0.15, or heavy overlap with the search-mask boundary are rejected. The geometric filter is intentionally loose so that long, thin true pathology (for example a subdural collection) is not discarded.

**Step 8 – Confidence.** Confidence starts conservatively (0.4–0.5 depending on stage) and increases with extreme z-score (+0.2), large physical area (+0.2) and high solidity (+0.1), capped at 1.0. A severity score reflects statistical extremity and size.

**Steps 9–10 – Emergency score and action.** Points for each finding are

`points = severity × confidence^1.5 × √(area / 500) × 40` (capped at 50 per finding).

The slice total maps to an action: **CONTINUE** (0–19), **WATCH** (20–44), **URGENT REVIEW** (45–79), **IMMEDIATE ALERT** (80–100).

*Worked example A – small gas pocket:* severity 0.3, confidence 0.4, area 150 px → 0.3 × 0.253 × 0.548 × 40 ≈ 2 points → CONTINUE.
*Worked example B – large cranial bleed:* severity 0.67, confidence 0.65, area 6000 px → 0.67 × 0.524 × 3.46 × 40 ≈ 49 points → URGENT REVIEW.

📷 [INSERT FIGURE 5.2: Flowchart of the ten steps (boxes in a vertical chain with the "reject" exits on the side for steps 0 and 7).]
📷 [INSERT FIGURE 5.3: One slice shown in three panels — (a) original HU slice, (b) search mask after anatomy suppression, (c) final bounding box. Capture from the live viewer or generate with a short Python script from a sample DICOM in `phase1_ingestion/sample_dicoms/`.]
📊 [INSERT TABLE 5.1: The four action levels, their score ranges and the recommended handling.]

## 5.6 Result Payload

Each processed slice is serialised as a `TriageResult` containing the slice number, body region, scan type, action, emergency score, processing time in milliseconds, slice statistics (mean, standard deviation, median, IQR, MAD) and a list of findings with anomaly type, bounding box, centroid, area, mean HU, confidence and severity.

## 5.7 Cross-Slice Finding Tracker

`finding_tracker.py` links 2D findings across consecutive slices using greedy nearest-neighbour matching of centroids with a drift limit (default 15 px). A track spanning at least three consecutive slices is declared spatially persistent. Single-slice flashes, typical of noise, are filtered out before the candidates move on. The module has no DICOM dependency and was tested with synthetic data: smooth drift gives one persistent track, a large jump gives two separate non-persistent tracks.

## 5.8 Volume Accumulator

`volume_accumulator.py` is the bridge to Phase 2. Four decisions are worth highlighting.

1. **Ordering by physical z position.** Slices are sorted by the z component of `ImagePositionPatient`, not by `InstanceNumber`. A unit test deliberately shuffles the two to prove the behaviour.
2. **Spacing from measurement.** Slice spacing is the median of actual inter-slice distances; the `SliceThickness` tag is nominal and may be incorrect.
3. **Triggering rule.** Phase 2 is triggered when the association is released or when the stream has stalled for 15 s, *and* at least 20 slices exist. The 20-slice floor is a sanity gate only; it never triggers by itself.
4. **One-shot guard.** A `_triggered` flag ensures a series starts Phase 2 at most once until `reset()` is called.

Additional properties: reentrant locking (`RLock`) so that a full reset on patient change cannot deadlock the ingestion worker; a record of completed series UIDs to prevent re-segmentation of the same series; and an `add()` call measured at under 5 ms for a 512×512 slice. At export, a **volume quality-control** step flags duplicate slice positions, z-gaps, thick slices, non-square pixels and unusual orientation.

📊 [INSERT TABLE 5.2: The seven DICOM tags and their purpose (use the table in README Package 1).]

## 5.9 The Phase 2 Trigger Bug and Its Fix

During integration testing the team found that Phase 2 was re-triggered for every slice after the 20-slice mark because `min_slices` had been acting as a trigger. A second defect was a race: the association-release event could fire Phase 2 before the worker thread had finished processing queued slices, producing partial volumes. A third was that a second concurrent connection could trigger early. The fix was a strictly ordered five-step release handler executed on its own background thread: (1) defer if other associations are still active; (2) drain the work queue; (3) flush buffered slices through triage; (4) mark the accumulator as released; (5) evaluate the trigger exactly once. Running this on a separate thread also freed the network handler to return immediately, so back-to-back patients could connect. This was an instructive example of concurrency defects that unit tests on single components would not have revealed.

📷 [INSERT FIGURE 5.4: A small before/after timeline showing the multiple-trigger bug versus the single-trigger fix.]

## 5.10 Patient Archive Manager

`dicom_archive.py` registers slices by study UID and demographics. On session close it compresses the raw DICOM files, analysis records and reports into a ZIP named by patient ID and timestamp, stores it in the archive folder and clears temporary storage. The same archive folder is searched by `prior_study_lookup.py` to find earlier studies for the same patient ID (Chapter 7).


---

## 5.11 Threshold Reference: The Single Source of Truth (`triage_config.py`)

Every numeric threshold used in the anatomy-suppression and confidence stages of Phase 1 lives in one dictionary, `TRIAGE_CONFIG`, instead of being scattered as literals through the triage code. The file header states the rule: to recalibrate any threshold, edit the configuration file, not the algorithm. This makes each parameter visible, named and citable in the report.

| Parameter | Value | Meaning and rationale |
|---|---|---|
| `bone_threshold_floor_hu` | 350 HU | Floor for the adaptive bone threshold. The per-slice P99 of the body sample is compared with this value and the larger one is used. A floor of 350 HU keeps contrast-enhanced vessels (about 200 HU) from being suppressed as bone, while cortical bone (always above 350 HU) is still removed. |
| `boundary_erosion_px` | head 8, chest 4, default 5 | Pixels eroded from the inner edge of the body mask before searching. The head needs deeper erosion because of the thick skull. |
| `large_air_component_px` | 5000 px | Air components larger than this are examined as possible lung fields or pneumothorax. |
| `small_airway_component_px` | 2000 px | Trachea and bronchi are always smaller than this and are always suppressed. |
| `lung_density_hu` | −980 HU | Separator between lung parenchyma and vacuum/background air. A real pneumothorax is about −900 to −960 HU, lung parenchyma about −700 to −900 HU, and background leaked into the body mask about −1024 HU. |
| `abdomen_subq_fat_band_px` | 15 px | Band from the body edge treated as subcutaneous fat. |
| `abdomen_gas_max_px` | 5000 px | Upper size of normal bowel or stomach gas. Larger collections become potential free air. |
| `abdomen_gas_solidity_min` | 0.25 | Compact gas is normal; irregular, sheet-like gas suggests pneumoperitoneum. |
| `abdomen_gas_hu_floor` | −700 HU | Compact gas above this is suppressed as normal; a secondary rule suppresses compact gas down to −950 HU (normal colonic haustral gas). |
| `pelvis_small_gas_px` | 2000 px | Small compact gas in rectum or bladder is suppressed. |
| `confidence_gate_display` | 0.30 | Findings at or above this confidence are shown live on the viewer. |
| `confidence_gate_borderline` | 0.10 | Findings between 0.10 and 0.30 are not pushed to the browser but are sent to Path A as raw material for corroboration. |
| `outer_body_band_px` | 18 px | Findings whose centroid lies within this distance of the body boundary are almost certainly in fat or skin; their confidence is capped at 0.15 so they never reach the display tier. |

**Two-tier confidence gate.** The display gate and the borderline gate deserve particular mention. A single threshold forces a trade-off: set it low and the live view floods with weak alerts; set it high and Path A has too little evidence to corroborate against. The design uses both: strong findings go to the screen, borderline findings travel silently to Phase 2, where they can gain value if the organ-wide sweep independently supports them. The configuration comment also records that the region-agreement log is intended to guide recalibration of the body-region heuristics.

📊 [INSERT TABLE 5.3: the table above, copied into Word.]

## 5.12 Module-by-Module Description of Phase 1

| Module | Responsibility | Key inputs | Key outputs | Notable design point |
|---|---|---|---|---|
| `dicom_listener.py` | DICOM C-STORE service, tag extraction, file saving | TCP associations on port 11112 | Slice dictionaries with pixel data and metadata | Safe defaults for missing tags; thread-safe association counters |
| `slice_buffer.py` | Re-ordering and gap handling | Slice dictionaries | Ordered slices | Watchdog timeout; drops a late slice rather than stalling |
| `hu_transform.py` | Slope/intercept conversion, padding removal | Raw pixel array | float32 HU array | No hard clipping at ingestion |
| `triage_screen.py` and helpers | Ten-step statistical engine | HU array | `TriageResult` | All thresholds read from configuration |
| `triage_config.py` | Named thresholds | – | Dictionary | Single point of recalibration |
| `finding_tracker.py` | Cross-slice linking | Per-slice findings | Tracks | Centroid drift limit 15 px; persistence of at least 3 slices |
| `volume_accumulator.py` | Volume bridge to Phase 2 | HU slices, findings, metadata | Ordered volume, series metadata, QC | z-ordering, one-shot trigger, RLock |
| `prior_study_lookup.py` | Finds earlier archives for the same patient | Patient ID, study UID | List of prior studies | Excludes the current study |
| `region_agreement_log.py` | Logs Phase 1 region guess versus Phase 2 region | Both labels | CSV rows | Empirical basis for recalibration |
| `dicom_archive.py` | Zips and clears a finished session | Session data | ZIP in the archive folder | Named by patient ID and timestamp |
| `pipeline.py` | Orchestrator | All of the above | WebSocket messages, Phase 2 trigger | Release handler runs on its own thread |
| `ws_server.py` | FastAPI/WebSocket server and control API | Pipeline output | Alerts, thumbnails, session control | Process management of the scanner replay |
| `ct_machine_emulator.py`, `replay_sender.py` | Scanner replay for tests | DICOM folder | C-STORE stream | Speed control and metadata injection |
| `generate_test_dicoms.py` | Synthetic series for tests | Parameters | DICOM files | Enables reproducible unit tests |

## 5.13 Control and Telemetry API of the Phase 1 Server

Besides the WebSocket channel `ws://localhost:8001/ws/alerts`, the server exposes REST endpoints that the front-end uses to run the clinical workflow.

| Endpoint | Method | Purpose |
|---|---|---|
| `/health`, `/api/health` | GET | Liveness and status check used by the start script and viewer |
| `/api/stats` | GET | Counters such as slices received and processed |
| `/api/events` | POST | Event hook for pipeline and front-end events |
| `/ws/alerts` | WebSocket | Real-time triage results |
| `/api/slices/{slice_id}/thumbnail` | GET | Thumbnail image of a slice |
| `/api/slices/{slice_id}/windowed` | GET | Slice rendered with a chosen window and level |
| `/api/session/current` | GET | Current patient/session state |
| `/api/session/start`, `/api/session/end` | POST | Begin and end a patient session |
| `/api/session/phase2-trigger` | POST | Manual Phase 2 trigger (for testing and recovery) |
| `/api/phase2/volumetric-data` | GET | Volumetric data from Phase 2 for the viewer |
| `/api/scanner/browse` | GET | Browse sample series folders for replay |
| `/api/archive/close-session` | POST | Zip the record and reset the pipeline for the next patient |
| `/api/system/shutdown`, `/api/system/cancel-shutdown` | POST/GET | Graceful shutdown with a cancel window (used by the browser beacon) |

The presence of a **cancel-shutdown** endpoint is a deliberate safety detail: a tab that is merely refreshed sends the same beacon as a tab that is closed, so the server waits briefly and lets the reloaded page cancel the shutdown.

📊 [INSERT TABLE 5.4: the endpoint table above.]

## 5.14 Complexity and Performance Considerations

| Step | Dominant operation | Complexity (N = pixels, M = body pixels, K = sampled pixels, C = components) | Speed-up technique |
|---|---|---|---|
| 0 Quality gate | Array statistics | O(N) | Single pass |
| 1 Body mask | Threshold, morphology, distance transform | O(N) per pass | Vectorised SciPy |
| 2 Region/scan type | Percentiles | O(M log M) | Sub-sampling |
| 3 Suppression | Connected components, dilation | O(N), the heaviest step | Region-specific branches only |
| 4 Baseline | Percentiles on sub-sample | O(K log K) | Every fourth pixel |
| 5–6 Outlier tests | Four vectorised statistics, labelling | O(N) | No Python loops over pixels |
| 7–8 Geometry/confidence | Per-component measurements | O(C) | – |
| 9–10 Score | Closed-form formula | O(C) | – |

The developer guide in the repository gives two rules that kept the engine fast: operations must be vectorised (no per-pixel Python loops), and heavy statistics must use sub-sampled arrays. A change that raised the average processing time above 50 ms was to be rejected.

## 5.15 Failure Modes of Phase 1 and How the Design Responds

| Failure mode | Cause | Design response |
|---|---|---|
| Corrupt slice | Network error or bad pixel data | Step 0 rejects it before it can disturb the baseline |
| Limb in field of view | Arms by the chest merge with the body | Mask uses opening/closing and fills only internal holes; documented limitation |
| Chest misread as abdomen | Diseased lungs reduce the lung fraction | Region is later re-determined by segmentation in Phase 2 |
| Metal artefact | Beam hardening | Geometric filter removes thin streaks; documented limitation for large scatter |
| Dropped slice | Packet loss | Gap detection in the buffer; volume QC reports z-gaps |
| Duplicate series | Same series replayed | Completed-series UID guard |
| Patient change | New patient connects | `_check_patient_change` and full reset under reentrant lock |
| Free air versus bowel gas | Similar HU | Size and solidity rules in the abdomen branch |

---

# CHAPTER 6: IMPLEMENTATION — PHASE 2 (3D SEGMENTATION AND CANDIDATE ANALYSIS)

Phase 2 converts a stack of screened slices into an organ-aware, volumetric assessment. It was built as nine work packages with acceptance checklists.

## 6.1 Package 0 – Schema Contracts

Before any implementation, the team froze three JSON schemas and the shared `Candidate` dataclass. This single decision removed most integration risk. Optional fields (for example radiomic texture features) default to empty so that older payloads continue to validate.

## 6.2 Package 1 – Handoff Infrastructure

This package, described in Chapter 5, extended Phase 1 so that it retains what it previously discarded: extended DICOM tags, the volume accumulator and the finding tracker, together with the dual-path trigger. Phase 2 is started as a separate **process** (`multiprocessing.Process`) rather than a thread so that the memory used by the deep-learning runtime is returned completely to the operating system when the job ends.

## 6.3 Package 2 – Volume Assembly and Segmentation Runner

`volume_builder.py` converts the ordered HU stack into a NIfTI volume with the correct orientation and spacing. `segment_runner.py` launches TotalSegmentator in an isolated subprocess, requests per-organ statistics, and parses the output. Each execution writes into its own timestamped run directory, so consecutive runs cannot overwrite one another. The artefacts are the assembled volume (`temp_volume.nii.gz`), the multi-label mask (`temp_seg.nii`) and the statistics file.

**Hardware-adaptive timeout.** Segmentation time depends strongly on whether a GPU is available. The runner computes a timeout as

`timeout = base × RAM multiplier + volume-size bonus`

where the base is 120 s for GPU and 600 s for CPU, the RAM multiplier ranges from 1.0 to 4.0, and the bonus adds 0–180 s for large volumes; the result is clamped between 60 s and 1800 s. This protects against hangs without causing premature failure on slow machines.

## 6.4 Package 3 – Organ Baseline and Region Detection

`organ_baseline.py` computes, for every organ the segmentation found, a **patient-specific** baseline from that organ's own voxels: the trimmed mean and standard deviation (P5–P95), median, MAD, Q1, Q3, IQR and the physical volume in cubic centimetres (voxel count × voxel volume). No population lookup table is used for this baseline. `region_detector.py` maps segmentation labels (including wildcard families such as vertebrae and ribs) to regions — neuro, cardiothoracic, abdomen-pelvis, spine and orthopaedic — and applies a majority vote. A special rule recognises a focused kidney–ureter–bladder (KUB) study when kidneys and bladder are present but liver and spleen are absent.

## 6.5 Package 4 – Path A: 3D Clustering of Phase 1 Seeds

`seed_clusterer.py` takes the persistent tracks from Phase 1 and converts them into 3D candidates, using Phase 1's evidence as a fast first signal. Path A candidates begin with the organ label "unclassified"; the organ context is added later (Section 6.7).

## 6.6 Package 5 – Path B: Independent Organ-Wide Sweep

Path A cannot find what Phase 1 missed. Path B therefore scans every segmented organ independently of Phase 1.

- Outliers are defined using the organ's **own** trimmed mean and standard deviation (default threshold 2.5 σ), so a liver that is naturally 80 HU in this patient is treated as normal at 80 HU but a cluster at 140 HU is flagged.
- Connected components are found with `scipy.ndimage.label` at voxel level, and volume is computed from the true component mask, not a bounding-box approximation.
- Persistence is measured as the number of distinct z-slices spanned (at least three), the correct three-dimensional notion for organ-derived components.
- Each candidate is created with organ label, local z-score and overlap fraction already filled in.

Tests confirm that a hyperdense blob is found, a homogeneous organ yields nothing, tiny components are filtered, and single-slice components fail persistence.

## 6.7 Package 6 – Merge, Backfill, Shape and Suppression

**Corroboration merge.** Path A and Path B candidates are matched by 3D bounding-box IoU (threshold 0.3). Inclusive integer bounds are used: width is `x_max − x_min + 1`. During design review the team found that omitting the `+1` made single-voxel-wide boxes have zero volume and an IoU of zero, silently defeating corroboration in the most common small-overlap case. On a merge, Path B supplies the spatial fields (more accurate, mask-derived) and Path A supplies the provenance fields (Phase 1 confidence, severity, anomaly type, candidate ID). A merged candidate is marked `corroborated=True`, the strongest signal in the system.

**Backfill.** Unmatched Path A candidates receive an organ label by majority vote of the segmentation labels inside their box, plus the same z-score and overlap formulas used in Path B.

**Shape descriptors.** Sphericity and margin curvature variance are computed from an HU-threshold mask inside the candidate box. Surface area averages the three voxel-face orientations, which is important for anisotropic spacing (thick slices).

**Suppression cascade.** Rules are evaluated in order and the first match wins; every candidate is returned with a machine-readable `suppression_reason` so that nothing is silently dropped.

| Rule | Condition (summarised) |
|---|---|
| not persistent | Fails persistence and not corroborated |
| small lung nodule | Lung label, long axis below 6 mm, cardiothoracic region |
| simple renal cyst | Renal label, mean below 20 HU, SD below 15 HU, sphericity above 0.7 |
| population common | Organ-local z-score below 2.5 and not corroborated |

Corroborated candidates are exempt from the persistence and population rules, and candidates that remain "unclassified" are never auto-suppressed; they are routed to manual review.

A pre-implementation field-by-field audit before this package identified five high- or medium-severity issues (missing organ context for Path A, an incorrect IoU formula, a potential overwrite of scoring fields, and two geometry approximations that had to be documented). All were resolved before coding.

## 6.8 Package 7 – Confidence Fusion, Scoring and Gating

`scorer.py` computes a fused confidence: Path A candidates use Phase 1 confidence, Path B candidates use organ overlap fraction, and corroborated candidates receive a 10 % bonus capped at 1.0. The emergency score reuses the validated non-linear form:

`score = severity × confidence^1.5 × √(volume_cc / 2.0) × 40`, capped at 50.

The routing gate is

- **SUPPRESSED** if the suppression stage rejected it;
- **AUTO_CONFIRMED** if corroborated, fused confidence ≥ 0.85 and score ≥ 35;
- **MANUAL_REVIEW** for everything else.

`phase2_api.py` serialises the result as `StructuredFindings` together with the full organ statistics and the detected region.

`findings_adapter.py` treats the **organ statistics as the primary organ list**, so every organ the segmentation found appears in the report. Normal organs are emitted with `status="normal"`, mean HU and volume; organs with surviving candidates are emitted as `anomaly_detected` with quantitative detail.

## 6.9 Package 8 – Calibration and Integration Testing

Calibration tests probe edge cases: single-voxel candidates, boundary-IoU merges and high-score but non-corroborated candidates. Integration tests mock the heavy PyTorch and SimpleITK dependencies so the whole pipeline can be exercised on machines without a GPU. Three tests that need a real GPU run of TotalSegmentator are skipped by design.

## 6.10 Report-Driven Enhancements to Phase 2

Experience with real outputs led to the following additions in `anatomy_context.py` and `findings_adapter.py`.

- **Orientation verification.** Left/right, anterior/posterior and superior/inferior are inferred from paired organs, spine versus body centroid and vertebral order. If an axis cannot be verified, directional words are withheld and only vertebral level and nearest structures are reported.
- **True contact detection.** Adjacent structures are determined by mask dilation (about 3 mm), not box overlap.
- **Intra-organ sub-localisation.** Position within the organ in patient terms (for example "lateral, posterior portion"), skipped for very small axes; described explicitly as approximate.
- **Unassigned lesions.** Candidates outside any organ are described by side, paravertebral position, vertebral level and nearest structures.
- **Coverage filter.** TotalSegmentator tries all 104 labels on every scan. When an organ is not truly covered (for example lung bases on an abdominal CT) a tiny fragment mask appears. A per-class minimum-coverage volume threshold removes such "ghost organs" (for instance a vertebra of 0.1 cc or a rib of 0.3 cc in an abdominal report).
- **Duplicate-organ fix.** Organs were previously emitted twice when the statistics were empty.

📷 [INSERT FIGURE 6.1: Phase 2 pipeline flowchart — Volume → Segmentation → Organ baseline → (Path A, Path B) → Merge → Suppression → Score/Gate → findings.json.]
📷 [INSERT FIGURE 6.2: Axial CT with TotalSegmentator overlay (coloured organs). Open `phase2_work/run_*/temp_seg/` NIfTI files in 3D Slicer or ITK-SNAP and take a screenshot.]
📷 [INSERT FIGURE 6.3: Diagram explaining IoU (two overlapping boxes, intersection shaded) and the single-voxel `+1` correction.]
📊 [INSERT TABLE 6.1: The five-rule suppression table and gate rules from Sections 6.7–6.8.]

## 6.11 Use of Pretrained Models and the Absence of Model Training

No neural network was trained or fine-tuned in this project. Training a custom nnU-Net on Kaggle's dual-GPU environment was considered during planning, but it was not carried out: it would have required a labelled lesion dataset, long GPU sessions and a validation protocol that were outside the time available. Instead, PRISM uses TotalSegmentator as a **pretrained, frozen** model, run in inference mode only. TotalSegmentator is itself an ensemble of nnU-Net networks trained by its authors on expert-annotated CT; PRISM inherits its organ masks but contributes no learning of its own. Planned model training is described in Chapter 14.

---

## 6.12 The Candidate Data Model in Detail

A `Candidate` represents one possible abnormality in 3D. Its fields are grouped by the lifecycle stage that owns them.

| Stage that writes it | Fields | Meaning |
|---|---|---|
| Creation (Path A or Path B) | `candidate_id`, `detected_by`, `centroid_3d`, `bbox_3d` = [x_min, y_min, z_min, x_max, y_max, z_max], `shape` (`volume_cc`, `long_axis_mm`, `short_axis_mm`, `sphericity`, `margin_curvature_variance`), `density_hu` (mean, min, max, std), `organ_label`, `organ_local_zscore`, `organ_overlap_fraction`, `phase1_confidence`, `phase1_severity`, `phase1_anomaly_type`, `persistence_ok` | Evidence at the moment of detection. Path B fills organ fields at birth; Path A starts as "unclassified". |
| Merge | `corroborated`, updated spatial fields, backfilled organ context, computed shape descriptors | Result of IoU matching |
| Filter | `suppressed`, `suppression_reason` | Result of the rule cascade |
| Score | `fused_confidence`, `emergency_score`, `gate` | Result of Package 7 |

`detected_by` is a list that can contain `phase1_seed`, `organ_sweep` or both; a candidate with both is, by definition, corroborated. The convention for all 3D boxes is the same in both paths, which was verified by cross-checking the two implementations before the merge step was designed.

## 6.13 Worked Numerical Example of the Phase 2 Chain

The following illustrative example (numbers chosen for clarity, not taken from a patient) shows how a single candidate moves through the stages.

1. **Baseline.** The right kidney contains 180,000 voxels. After trimming the lowest and highest 5 %, the trimmed mean is 32 HU and the trimmed standard deviation is 8 HU. The voxel volume is 0.002 cc, so the organ volume is 360 cc.
2. **Path B outlier threshold.** With `outlier_sigma = 2.5`, voxels above 32 + 2.5 × 8 = 52 HU (or below 12 HU) are outliers.
3. **Component.** A connected component of 700 outlier voxels spans 6 slices. It exceeds the minimum of 10 voxels and the minimum of 3 slices, so it becomes a candidate with `volume_cc = 700 × 0.002 = 1.4`.
4. **Organ context.** `organ_label = kidney_right`; if the component mean is 70 HU, then `organ_local_zscore = (70 − 32) / 8 = 4.75`.
5. **Path A.** Phase 1 had tracked a persistent 2D finding at the same place with confidence 0.6. The two boxes overlap with IoU 0.45, which is above 0.3, so they merge: `corroborated = True`, spatial fields from Path B, `phase1_confidence = 0.6` retained.
6. **Suppression.** The candidate is persistent; it is corroborated so the population rule is skipped; it is not a simple renal cyst because its mean HU is above 20. It survives.
7. **Scoring.** Fused confidence is the blended value plus the 10 % corroboration bonus, capped at 1.0. Suppose it equals 0.88. With severity 0.7 and volume 1.4 cc, score = 0.7 × 0.88^1.5 × √(1.4/2.0) × 40 ≈ 0.7 × 0.825 × 0.837 × 40 ≈ 19.3.
8. **Gate.** Corroborated and confidence 0.88 ≥ 0.85, but the score 19.3 is below 35, so the gate is **MANUAL_REVIEW**, not AUTO_CONFIRMED. The three conditions must all be met for auto-confirmation, so a small lesion is never auto-confirmed on confidence alone.

This example illustrates why the gate has three conditions: statistical certainty and clinical size/urgency are both required.

## 6.14 Phase 2 Run Artefacts and Observed Statistics

Each run writes into its own folder under `phase2_work/`. The repository currently contains 28 run folders created between 23 August and 4 November 2026. Of these, 26 contain a `statistics.json` file with per-organ baselines and 25 contain a detected region file. Findings are saved as `findings.json` with the series and study UIDs, the region, the generation time, the candidate count and the list of candidates. The measured observations from these runs are presented in Section 10.1.5.

## 6.15 Why Segmentation Runs in a Separate Process

TotalSegmentator uses PyTorch, which allocates large GPU and host tensors and does not always release them inside a long-lived server process. By launching it from a `multiprocessing.Process` and, within that, calling TotalSegmentator as a subprocess, the operating system reclaims all memory when the run finishes. A side benefit is fault containment: a crash or timeout in segmentation cannot take down the DICOM listener, so an ongoing scan continues to be received even if Phase 2 fails. The dynamic timeout of Section 6.3 completes the protection against hangs.

---

# CHAPTER 7: IMPLEMENTATION — PHASE 3 (REPORT GENERATION)

## 7.1 Philosophy: The Report Is a Draft and the Numbers Are Sacred

Phase 3 accepts the structured findings JSON as the **single source of truth**. A language model is permitted to make the sentences read more naturally, but never to add, remove or modify a clinical fact. Where the model fails to respect this, its output is discarded and the deterministic report is used. This design converts an unsafe capability (free text generation) into a bounded one.

## 7.2 Two-Tier Architecture

```
StructuredFindings JSON
        │
        ▼
Deterministic Template Engine  ──►  Draft report (zero hallucination)
        │
        ▼
LLM phrasing pass (llama3.2:3b, temperature 0.2)
        │
        ▼
Regex Validator ── pass ──► LLM-polished report
        └─────── fail ──► Template report (automatic fallback)
        │
        ▼
JSON storage ──► REST API ──► Report studio
```

## 7.3 Template Engine

`template_engine.py` writes four mandatory sections.

- **INDICATION:** from patient demographics, modality, body region and — when available — the clinical question taken verbatim from the DICOM header or typed by the user. If none exists, the report says so rather than inventing one.
- **TECHNIQUE:** scanner, slice thickness, kVp, kernel and contrast details read from the header. When contrast tags are absent the text says "not recorded in the DICOM header" and may give an inference hint worded as an inference. An earlier statement about multiplanar reformats was removed because it could not be verified.
- **FINDINGS:** every organ that survived the coverage filter, grouped by body system. Normal organs read "Unremarkable. Mean density X HU. Volume Y cc." Abnormal organs list size, volume, density, sub-location and adjacent structures. Unclassified lesions each receive one numbered line with position, size, volume and HU.
- **IMPRESSION:** numbered points grouped by body system, with counts, bilateral flags and the largest lesion size; reduced or enlarged organs appear first as their own category; a single shared closing statement replaces repeated disclaimers; quality-control caveats are appended.

A **COMPARISON** section lists archived prior studies found for the same patient ID and states clearly that automated image comparison is *not* performed.

📷 [INSERT FIGURE 7.1: Screenshot of a generated report from the report studio showing all four sections. Use a de-identified or test patient only.]
📷 [INSERT FIGURE 7.2: Side-by-side: structured JSON fragment (left) and the corresponding report sentence (right), with arrows connecting each number to its source field. This illustrates traceability.]

## 7.4 The Validator

`validator.py` checks that the report preserves every required fact. Several defects were found and fixed while aligning it with the template engine:

| Problem found | Fix |
|---|---|
| Density strings treated as millimetre measurements | A dedicated HU normaliser that does not append "mm" |
| Range patterns like "−10 to 45 HU" captured only one bound | Extractor anchors on every HU token and collects all numbers in the preceding window |
| Internal metrics (sphericity, density SD) demanded in text although never printed | Removed from the mandatory set |
| Volume treated as a linear measure | Volume keys excluded from the mm check |
| Organ naming mismatches (lung lobe, kidney cyst, oesophagus) | Accept either the raw key words or the display label |
| LLM could introduce a number that did not exist | A reference-text check rejects numbers present in the LLM output but absent from the template |

The mismatch between validator and template originally produced 12 failing tests; after the changes all pass.

## 7.5 Language Model Selection

The team's first plan was a 7-billion-parameter model (Mistral 7B). Testing the models on the target hardware showed:

| Model | Size | Fit in 4 GB VRAM | Time per report | Decision |
|---|---|---|---|---|
| `llama3.2:3b` | ~2.0 GB | Fully | ~2–3 s | **Adopted** |
| `qwen2.5:3b` | ~1.9 GB | Fully | ~2–3 s | Equivalent alternative |
| `meditron:7b` | ~4.1 GB | Spills to RAM | ~15–20 s | Rejected: slow, adds little over a deterministic base |
| `llama3.2-vision` | ~7.8 GB | No | Failed on text endpoint | Incompatible |

The deciding argument was architectural: because the template already supplies all facts, a larger model offers almost nothing and costs time and memory. The model is configured at low temperature and instructed not to change numbers, headers or organ entries.

📊 [INSERT TABLE 7.1: the model comparison above.]

## 7.6 Storage and REST API

A storage abstraction persists each report as JSON, which can later be replaced by a database without changing the API. The FastAPI service exposes report generation, retrieval, listing, update and signing endpoints and automatic Swagger documentation. [Add a table of endpoints by opening `phase3_reporting/api/report_routes.py` and listing path, method and purpose.]

The repository contains more than thirty stored report records created during development and demonstrations between August and November 2026, many of them regenerated versions for the same test patient.

## 7.7 Prompt Engineering

`prompts.py` carries a strict system prompt: preserve section headers and numbering, never alter figures, never remove organ entries, produce plain clinical prose. The prompt was updated when the report gained the COMPARISON header and numbered impression lists so that the model keeps them intact.

## 7.8 Report Enrichment (Cross-Phase Upgrade)

Early reports resembled a measurement dump. The enrichment work made them read like a CT report using only facts that come from the DICOM header or from geometry of the segmentation: clinical indication, header-derived technique, prior-study comparison, volume quality-control, sub-localisation, organ contact commentary, volume-deviation category and grouped impression. Large lesions (50 mm or more) add a mass-effect advisory, and for hepatic lesions the report states that biliary dilatation and portal/hepatic venous patency are not assessable from segmentation and need radiologist review, because TotalSegmentator does not segment the intrahepatic biliary tree. This is an example of the system stating what it cannot know.

A **Clinical Indication** text box was added to the Generate page; if filled, it overrides the header value.


---

## 7.9 The Phase 3 Data Model

Phase 3 defines its input and output with Pydantic models, which validate every incoming payload.

| Model | Key fields | Notes |
|---|---|---|
| `StructuredFindings` | `study_id`, `modality`, `protocol`, `region`, `organs` (at least one), `study_date`, patient fields, `indication`, `referring_physician`, `accession_number`, `technique`, `comparison`, `volume_qc`, `orientation_verified` | `extra` fields are allowed, so new Phase 2 outputs do not break old consumers |
| `OrganFinding` | `organ`, `status` (normal / anomaly_detected / not_visualised), `dimensions_mm`, `mean_density_hu`, `location`, `anomalies`, `adjacent_structures`, `touches_fov_edge`, `unassigned` | One entry per organ |
| `Anomaly` | `anomaly_id`, `type`, `location`, `shape`, `density_hu`, `sub_location` | `fpr_score` is available as an optional field for the future classifier |
| `AnomalyShape` | `volume_cc`, `long_axis_mm`, `short_axis_mm`, `sphericity`, `margin` | |
| `DensityHU` | `mean`, `min`, `max`, `std` | |
| Report record | `study_id`, `modality`, `protocol`, patient fields, `findings`, `impression`, `validated`, `validation_reason`, `status` (draft/signed), `source` (template/llm), `created_at`, `updated_at`, `signed_at` | Stored as JSON |

The forward-compatibility choice (`extra = allow`) was important because the report-enrichment work added many optional fields without any change to the earlier phases.

## 7.10 REST API of the Reporting Service

The service is a FastAPI application whose router is mounted under `/api/v1`; automatic interactive documentation is available at `/docs`.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/generate-report` | POST | Accepts `StructuredFindings`, returns the generated draft report |
| `/api/v1/report/{study_id}` | GET | Retrieves the current draft |
| `/api/v1/report/{study_id}` | PUT | Saves the radiologist's edits to findings and/or impression |
| `/api/v1/sign-report` | POST | Finalises and signs the report |
| `/api/v1/reports` | GET | Lists all stored reports (administrative) |
| `/health` | GET | Liveness check used by the start script |

Cross-origin access is configured through middleware so that the React application on port 5173 can call the service on port 8005.

📷 [INSERT FIGURE 7.3: Screenshot of the Swagger page at http://127.0.0.1:8005/docs showing these endpoints.]

## 7.11 Report Lifecycle

```
StructuredFindings ─► generate-report ─► status = draft (source = template or llm)
                                         │  PUT /report/{id}  (edits, any number of times)
                                         ▼
                                   sign-report ─► status = signed (locked, signed_at set)
                                         │  "Edit Report" in the UI re-opens it as a revision
                                         ▼
                                   re-sign ─► stored version replaced
```

The `source` field records whether the text delivered is the deterministic template or the LLM-refined version, and `validated` plus `validation_reason` record the outcome of the checks. This provides an audit trail of how each report came into being.

## 7.12 The Validation Layers in Detail

The validator applies several independent checks and returns the first failure reason; any failure triggers fallback to the template text.

1. **Section headers** — all required headers (INDICATION, TECHNIQUE, FINDINGS, IMPRESSION) must be present.
2. **Mandatory facts** — each organ name, each anomaly type and each anomaly volume present in the structured data must appear in the text.
3. **Numbers** — every number in the structured data must appear in the text, using normalised forms (HU ranges, millimetre values, volumes).
4. **Reference-text check** — no number may appear in the LLM output that is absent from the template reference, which stops invented values.
5. **Normalisation rules** — HU strings are lower-cased and whitespace-collapsed without adding units; volume keys are excluded from linear-measurement matching.

The reasons recorded in the stored development reports show these checks working (Section 10.1.6): messages such as *Volume missing*, *Organ name missing*, *Anomaly type missing*, *Numbers missing* and *Missing required sections* are exactly the layers above.

## 7.13 Impression Synthesis Logic

The Impression is built by rules, not by the language model:

- Organs with volume deviations are listed first as their own category, with the word *marked* used when the volume is below 50 % or above 150 % of the reference bound.
- Volumes below 10 % of the lower reference bound add a verification caveat, explaining that a very small volume may reflect true atrophy or absence, a segmentation limitation, or incomplete coverage.
- Organs touching the scan boundary are flagged as partially included, and the text states that measured volume may be underestimated.
- Anomalies are grouped by body system, with a count, a bilateral flag and the largest lesion size.
- A cross-system summary and one shared closing statement follow; quality-control caveats are appended last.

The reference ranges used for the volume comparison come from a table of generic adult values in the template engine; in the segmentation adapter a second table gives the *minimum coverage volume* for each organ class, below which a structure is treated as an incompletely scanned fragment. Illustrative entries are: liver 150 cc, spleen 15 cc, pancreas 8 cc, kidneys 25 cc each, stomach 20 cc, small bowel 30 cc, colon 30 cc, heart 80 cc, aorta 5 cc, each lung lobe 30–60 cc. These are design values to avoid ghost organs, not diagnostic limits.

📊 [INSERT TABLE 7.2: A short table of five or six organs with (a) typical reference range in the template engine and (b) minimum coverage threshold in the adapter. Copy the values from `_ORGAN_REFS` in `template_engine.py` and `_MIN_COVERAGE_CC` in `findings_adapter.py`.]

## 7.14 Anatomical Reasoning Rules (`anatomy_context.py`)

This module is where the report acquires clinically meaningful wording from purely geometric facts.

- **Orientation inference.** Left and right are inferred from the centroids of paired organs (for example the liver lies on the patient's right and the spleen on the left); anterior and posterior from the position of the spine relative to the body centroid; superior and inferior from the order of vertebral levels. If these agree, `orientation_verified` is true.
- **Contact detection.** Each organ mask is dilated by about 3 mm and any other mask that overlaps the dilated region is recorded as an adjacent structure. This is more reliable than bounding-box overlap, which would list structures that are merely close.
- **Sub-location.** For lung lesions the report uses central/peripheral, anterior/posterior and upper/lower; for other organs medial/lateral or right/left-sided, anterior/posterior and superior/inferior. The centroid position inside the organ's bounding box is divided into thirds. Because the method is approximate, the report says "approximate location".
- **Unassigned lesions.** A candidate not inside any organ is described by side, paravertebral position, vertebral level and nearest segmented structures, for example "right paravertebral region, at the T10 level".
- **Mass-effect advisory.** Lesions of 50 mm or more add a sentence advising that mass effect on adjacent structures should be assessed.

---

# CHAPTER 8: FRONT-END, 3D VISUALISATION AND DEPLOYMENT

## 8.1 Front-End Overview

The client is a React 18 single-page application built with Vite and styled with a dark, clinical look. The main routes are the Dashboard, the Live Viewer, the Generate page, the Reports list and the Report detail / editor.

## 8.2 Live Viewer and the Three-State Session Machine

The viewer draws each streamed slice on an HTML5 canvas, offers window/level presets and overlays bounding boxes as SVG strokes. Its scanner control is a deterministic three-state machine designed to protect patient data integrity.

| State | Button | Behaviour |
|---|---|---|
| `ready` | ▶ Start Scan | Requires Patient ID, Name, Age, Sex; resets memory and opens the WebSocket |
| `scanning` | ⏹ Stop Scan & Close Record | Shows live count of received slices; stop opens an archive confirmation |
| `done` | 🗜 Archive & Close Patient Record | Pulses amber when streaming ends; keeps all data in memory until the radiologist confirms archiving |

The "done" state deliberately never returns to "ready" by itself, so a user cannot lose an unreviewed study. Confirming archival calls the close-session endpoint, which zips the record, clears browser state and the backend buffers and returns to `ready`, allowing the next patient without restarting anything.

📷 [INSERT FIGURE 8.1: Live viewer screenshot while scanning — CT slice, bounding box, findings panel, emergency score and the green "Live" indicator.]
📷 [INSERT FIGURE 8.2: Pipeline progress panel showing Phase 1 ✔, Phase 2 running, Phase 3 pending, with elapsed timer.]
📷 [INSERT FIGURE 8.3: The three button states side by side (green, red, amber).]

## 8.3 Report Studio

When Phase 3 finishes, the viewer shows a three-second countdown and navigates to the draft editor. The radiologist can edit findings and impression freely, draw a signature on the pad, click **Sign & Finalize** (which locks all inputs to prevent tampering), reopen a signed report with **Edit Report** (revisions replace the stored version on re-signing), and export a PDF containing demographics, numerical HU telemetry, findings and the signature image. The PDF generator uses stored values only; it does not invoke any language model.

📷 [INSERT FIGURE 8.4: Report editor screenshot (unsigned draft).]
📷 [INSERT FIGURE 8.5: Signature pad and the locked, signed report.]
📷 [INSERT FIGURE 8.6: First page of the exported PDF.]

## 8.4 3D Visualisation

For spatial understanding, selected organ or lesion masks are converted to triangle meshes using the marching-cubes implementation in scikit-image, which extracts an iso-surface from the binary mask at a specified level while accounting for voxel spacing. The meshes are exported (for example as JSON/GLB) and rendered with Three.js, where the radiologist can rotate, zoom and toggle structures. Candidate lesions can be shown in a contrasting colour inside the translucent host organ.

[Confirm with the team which of these is in the final build: mesh generation in the backend, a viewer component in the front-end, or an offline demo. Describe only what exists.]

📷 [INSERT FIGURE 8.7: 3D rendering of one organ (e.g., liver or kidney) with a highlighted lesion candidate.]

## 8.5 Process Control and Graceful Shutdown

The WebSocket/control server (`ws_server.py`, port 8001) starts and stops the scanner replay process, resets pipeline memory for new patients, closes sessions, and performs full-system shutdown. The set of running process identifiers is recorded in `.prism_pids.json`. A browser beacon on tab close triggers the shutdown endpoint so that no orphan Python or Node processes remain and the ports (11112, 8001, 8005, 5173) are released.

## 8.6 Replay Utility

Because a real scanner was not available, `ct_machine_emulator.py` and `replay_sender.py` act as a C-STORE client that streams DICOM series from a folder at a configurable speed, injecting patient metadata. This allowed repeated, controlled tests of the entire pipeline using the sample series stored under `phase1_ingestion/sample_dicoms/`. `generate_test_dicoms.py` creates synthetic series for unit tests.

---

## 8.7 Front-End Component Structure

| Area | Files | Purpose |
|---|---|---|
| Pages | `Dashboard.tsx`, `LiveViewer.jsx`, `Generate.tsx`, `ReportsList.tsx`, `ReportDetail.tsx` | Main screens |
| Layout | `Layout.tsx`, `Navbar.tsx`, `Footer.tsx` | Common frame with the stepper for Phase 1 → 2 → 3 |
| Reports | `ReportTemplate.tsx`, `report-template.css`, `pdfGenerator.ts` | On-screen report and PDF export |
| UI parts | `SignaturePad.tsx`, `Modal.tsx`, `Toast.tsx`, `Badge.tsx`, `Button.tsx`, `StatusDot.tsx` | Reusable controls |
| State and data | `PatientSessionContext.tsx`, `useHealth.ts`, `useReports.ts`, `prismApi.ts` | Patient session state, service health polling, report access and API wrapper |

The `PatientSessionContext` keeps the mandatory demographics (ID, name, age, sex) available across pages so that they are validated once and stamped onto the report. The `useHealth` hook polls the service health endpoints, which allows the interface to show whether the ingestion server, the reporting service and the language model are available.

## 8.8 Usability Considerations

- **Mandatory fields** with inline validation reduce unlabeled or mislabeled studies.
- **Windowing presets** let the user view lungs, soft tissue and bone with standard window/level pairs.
- **Progress panel** shows the phase being executed and the time elapsed, so the user knows that a long segmentation is running and not hung.
- **Countdown before navigation** prevents the page from changing under the user without warning.
- **Lock-on-sign** prevents accidental edits after finalisation.
- **Dark theme** reduces glare in reading rooms.

## 8.9 Installer and Start-Up Logic

The installer performs seven main checks and actions: detect the Python version, create the virtual environment, detect the GPU (CUDA on Windows/Linux, MPS on macOS, otherwise CPU) and choose the matching PyTorch build, install the requirements of all three phases, install Ollama if absent, pull the model (`llama3.2:3b`), and install the Node.js dependencies of the front-end. The start script performs a pre-flight check that the language-model server responds, launches the services, writes the process IDs to `.prism_pids.json`, waits for the ports to open and then launches the browser.

---

# CHAPTER 9: TESTING AND VERIFICATION

## 9.1 Test Strategy

Testing was organised in layers: unit tests for each module; acceptance checklists per package; integration tests of whole phases with heavy dependencies mocked; and manual end-to-end runs with the replay utility. Concurrency was tested explicitly because the most serious defects found were threading and trigger-ordering problems.

## 9.2 Documented Test Results

| Scope | Tests | Result (as documented in the repository) |
|---|---|---|
| Package 1 (handoff, accumulator, tracker, tags) | 25 | All passed; full suite 136 passed, 2 skipped |
| Package 3 (baseline, region) | 11 | All passed |
| Package 5 (organ sweep) | 4 | All passed |
| Package 6 (merge, suppression) | 34 | All passed; full suite 176 passed, 3 skipped |
| Packages 7 and 8 (scoring, calibration, integration) | 12 | All passed |
| Phase 3 reporting suite | 88 | All passed (after validator/template alignment) |

The three skipped tests require a real GPU run of TotalSegmentator.

📊 [INSERT TABLE 9.1: the table above. **Before submission, run `python -m pytest -q` in the project root and replace this table with your final, current counts; paste a screenshot of the final summary line.**]
📷 [INSERT FIGURE 9.1: Screenshot of the pytest summary line from the final run.]

## 9.3 Known Failing Tests

The pytest cache and a verification run made while preparing this report show that **five tests in `phase1_ingestion/tests/test_triage_screen.py` fail** (ground-glass nodule, solid nodule, both types, bounding box contains nodule, hypodense ground glass). The README acknowledges that this module has pre-existing failures unrelated to the later report work. These tests appear to target an earlier nodule-oriented formulation of the screening engine, whereas the engine was later generalised to a universal, disease-agnostic approach. They should be either updated to the current behaviour or retired, and the report should say so plainly. [Verify this on your final commit and state the outcome.]

## 9.4 Selected Acceptance Evidence

- The accumulator orders slices by z-position even when instance numbers are deliberately shuffled.
- A slice count of 20 alone does not trigger Phase 2; an association release or a stall timeout does, and only once.
- The merge step returns an IoU of exactly 1.0 for identical single-voxel boxes (inclusive-bounds correction).
- Corroborated candidates are exempt from the population rule; unclassified candidates are never auto-suppressed; no candidate is silently dropped.
- The scoring stage leaves untouched the fields it does not own.
- The validator rejects numbers introduced by an LLM that are absent from the template.
- The accumulator `add()` operation stays below 5 ms for a 512×512 slice.

## 9.5 Manual End-to-End Tests

The full pipeline — replay, live viewing, Phase 2 launch, report generation, signature and PDF export, archival and the next patient — was repeated over several patient identities. The `exports/` folder holds the resulting archives (more than a dozen patient ZIP files created between August and October 2026), and `phase3_reporting/storage/reports/` holds the generated report records.

## 9.6 Region-Agreement Log

`region_agreement_log.py` records Phase 1's guess of body region next to the region later determined by segmentation. The log contains ten comparison records. All ten are marked as non-matching; on inspection, nine of them differ only in vocabulary ("abdomen" from Phase 1 versus "abdomen_pelvis" from Phase 2), and one is a genuine disagreement (Phase 1 "chest" versus Phase 2 "abdomen_pelvis") on a study from a public archive series. This is an interpretation made while preparing this report: it shows that the two stages use different label vocabularies and that a normalising map should be added before the log is used as an accuracy metric.

📊 [INSERT TABLE 9.2: Ten rows from `logs/region_agreement.csv` with columns phase1_guess, package3_actual, match, plus a column "interpretation (vocabulary / genuine)".]

---

## 9.7 Test-Case Catalogue

The following table lists representative named tests from the repository, grouped by what they prove. It can be used directly in the report as the test-case table.

| ID | Module | Test (name in repository) | Purpose | Result |
|---|---|---|---|---|
| T1 | Listener | `TestDicomTagExtraction` (4 tests) | All seven new DICOM tags captured with defaults | Pass |
| T2 | Accumulator | `test_ordering_disagrees_with_instance_number` | Z-order wins over instance number | Pass |
| T3 | Accumulator | `test_association_release_trigger` | Release triggers Phase 2 | Pass |
| T4 | Accumulator | `test_slice_floor_gate` | 20 slices alone do not trigger | Pass |
| T5 | Accumulator | `test_timeout_trigger` | Stall timeout triggers independently | Pass |
| T6 | Accumulator | `test_accumulator_add_is_fast` | add() under 5 ms | Pass |
| T7 | Accumulator | `test_accumulator_thread_safe` | Concurrent adds are safe | Pass |
| T8 | Tracker | `test_smooth_drift_single_track` | Smooth drift forms one persistent track | Pass |
| T9 | Tracker | `test_large_jump_separate_tracks` | Large jump gives two non-persistent tracks | Pass |
| T10 | Region | `test_pure_chest_classification`, `test_pure_abdomen_classification`, `test_head_classification` | Region detection from hand-built label sets | Pass |
| T11 | Region | `test_mixed_classification`, `test_kub_clinical_override`, `test_spine_wildcards`, `test_ortho_wildcards` | Mixed regions, KUB rule, wildcard mapping | Pass |
| T12 | Baseline | `test_baseline_math_correctness`, `test_tiny_baseline`, `test_empty_baseline` | Statistics match ground truth; small and empty arrays do not crash | Pass |
| T13 | Sweep | `test_hyperdense_component_detected` | A planted hyperdense blob is found | Pass |
| T14 | Sweep | `test_no_outliers_returns_empty` | Homogeneous organ gives no candidates | Pass |
| T15 | Sweep | `test_tiny_component_filtered_out`, `test_single_slice_component_not_persistent` | Size and persistence filters | Pass |
| T16 | Merge | `test_corroborated_merge_high_iou` | IoU merge; Path B spatial fields win; Path A provenance kept | Pass |
| T17 | Merge | `test_iou_identical_single_voxel_boxes` | Inclusive-bounds fix returns 1.0 | Pass |
| T18 | Merge | `test_backfill_assigns_organ_label`, `test_backfill_zscore_is_point_estimate` | Organ context for Path A | Pass |
| T19 | Filter | `test_unclassified_candidate_never_suppressed` | Unclassified goes to manual review | Pass |
| T20 | Filter | `test_corroborated_exempt_from_population_common` | Corroboration exempts population rule | Pass |
| T21 | Filter | `test_all_candidates_returned_none_dropped` | Nothing silently dropped | Pass |
| T22 | Filter | `test_fused_confidence_untouched_full_pipeline` | Merge stage does not touch scoring fields | Pass |
| T23 | Scorer | `test_fused_confidence_corroborated`, `test_scorer_handles_suppressed_candidates` | Fusion bonus and suppressed gate | Pass |
| T24 | API | `test_export_findings_creates_json`, `test_full_phase2_pipeline_p7_outputs` | Serialisation and full lifecycle | Pass |
| T25 | Phase 3 | template, validator, storage, API and enrichment suites | Report content and safety checks | 88 pass |

📊 [INSERT TABLE 9.3: the catalogue above. If you need to shorten it, keep T2, T4, T17, T19, T21 and T22 as the most instructive rows.]

## 9.8 Manual Test Scenarios

| Scenario | Steps | Expected result | Observed (fill in) |
|---|---|---|---|
| S1 Normal flow | Enter patient data, start replay, wait | Live alerts, Phase 2 and 3 run, draft opens | [ ] |
| S2 Out-of-order slices | Replay with shuffled order | Slices processed in order, no stall | [ ] |
| S3 Missing slice | Remove one file from a series | Gap detected, volume QC warns, processing continues | [ ] |
| S4 Second patient | Close and archive, start new patient without restart | New session works, old data cleared | [ ] |
| S5 Same series twice | Replay an already-completed series | Completed-series guard prevents re-segmentation unless reset | [ ] |
| S6 LLM unavailable | Stop Ollama or set `SKIP_LLM=true` | Template report delivered, source = template | [ ] |
| S7 LLM alters a number | Use a test hook that changes a value | Validator rejects, fallback to template | [ ] |
| S8 Edit and sign | Edit text, sign, try to edit | Inputs locked after signing | [ ] |
| S9 Revision | Click Edit Report, change, re-sign | Stored version replaced | [ ] |
| S10 Browser closed | Close the tab | Services stop and ports are released | [ ] |
| S11 Page refresh | Refresh during use | Shutdown cancelled | [ ] |
| S12 Mandatory fields | Leave patient fields empty | Start button blocked with inline messages | [ ] |

📷 [INSERT FIGURE 9.2: A screenshot for two or three of these scenarios (for example S6 showing source = template, and S8 showing the locked report).]

---

# CHAPTER 10: RESULTS AND DISCUSSION

## 10.1 What Was Achieved

### 10.1.1 Functional Results

| Capability | Status |
|---|---|
| Live DICOM C-STORE ingestion with reorder buffer and gap recovery | Achieved |
| HU conversion and padding removal | Achieved |
| Disease-agnostic ten-step statistical screening | Achieved (preliminary validation) |
| Real-time streaming to the browser with overlays | Achieved |
| Z-ordered volume assembly with one-shot Phase 2 trigger | Achieved |
| Multi-organ segmentation (TotalSegmentator) with hardware-adaptive timeout | Achieved |
| Patient-adaptive organ baselines and region detection | Achieved |
| Path A / Path B candidates, IoU corroboration, suppression cascade | Achieved |
| Fused confidence, emergency score, routing gate | Achieved |
| Structured four-section report with COMPARISON | Achieved |
| LLM phrasing with validation and automatic fallback | Achieved |
| Edit, sign, lock, revise, PDF export | Achieved |
| Patient archiving and multi-patient succession without restart | Achieved |
| Cross-platform installer and start scripts | Achieved |

### 10.1.2 Performance Results (Preliminary)

| Metric | Design target | Observed |
|---|---|---|
| Phase 1 time per slice | < 50 ms | 20–45 ms on a commodity CPU |
| Accumulator insertion | < 10 % of the 50 ms budget | < 5 ms for 512×512 |
| Viewer throughput | ≥ 20 fps | ≥ 20 fps (canvas, WebSocket) |
| LLM report phrasing | Interactive | About 2–3 s for `llama3.2:3b` on a 4 GB GPU |
| Template fallback | Always available | Yes (`SKIP_LLM` or validator rejection) |

> [!IMPORTANT]
> The repository's own validation section states that these are **preliminary tests and design targets, not formal clinical guarantees**. Keep this wording in the submitted report.

📊 [INSERT TABLE 10.1: Your own measured timings. Suggested procedure: run a replay of one series, copy the `processing_time_ms` values from the WebSocket log into a spreadsheet, and compute mean, median, 95th percentile and maximum. Also record Phase 2 wall-clock time with and without GPU, and Phase 3 time with and without the LLM.]
📷 [INSERT FIGURE 10.1: Histogram of per-slice processing time in ms from the spreadsheet above, with a vertical line at the 50 ms target.]
📷 [INSERT FIGURE 10.2: Bar chart — Phase 1 / Phase 2 / Phase 3 average time for one study.]

### 10.1.3 Example Case Walk-Through

[Pick one test study. Describe: series size (slices), scanner replay speed, number of slices flagged by Phase 1 and their action levels; Phase 2 region detected, number of organs segmented, number of candidates from Path A and Path B, number corroborated, number suppressed with reasons, number routed to AUTO_CONFIRMED / MANUAL_REVIEW; the generated report's Impression.]

📷 [INSERT FIGURE 10.3: The same study shown at three moments: Phase 1 alert on a slice, Phase 2 segmentation overlay, Phase 3 report excerpt.]

### 10.1.4 Engineering Quality Results

- Contract-first design prevented integration failures between sub-teams.
- The `Candidate` lifecycle ownership rule made later bugs easy to localise.
- Process isolation for segmentation removed memory leaks between runs.
- The validator caught hallucination-style number changes in tests.
- A single command installs and launches the entire system.

### 10.1.5 Quantitative Analysis of the Stored Phase 2 Runs

The development folders contain the outputs of 28 Phase 2 runs (23 August to 4 November 2026). For this report the saved `statistics.json`, `region.txt` and `findings.json` files were analysed. The runs are repeated executions on **five distinct CT series** (several series were re-run many times while the software was being developed), so the numbers below describe system behaviour on a small, repeated test set and are **not** an independent accuracy measurement.

**Segmentation coverage.** Twenty-six runs produced per-organ statistics. The number of structures with statistics per run was 40 in twelve runs, 42 in five runs, 45 in two, 57 in five, 72 in one and 117 in one (mean 48.2, median 42). The increase and variation correspond to changes in the segmentation mode and to the coverage filter added later. In all 25 runs with a recorded region, Phase 2 classified the scan as **abdomen_pelvis**, consistent with the abdominal test series used.

**Candidate volume.** Across the 25 runs with a `findings.json`, 4,480 candidate records were produced in total.

| Quantity | Value |
|---|---|
| Runs analysed | 25 |
| Distinct series | 5 |
| Candidates per run (minimum / median / mean / maximum) | 113 / 155 / 179.2 / 761 |
| Candidates detected by organ sweep only (Path B) | 3,958 (88.3 %) |
| Candidates detected by Phase 1 seed only (Path A) | 443 (9.9 %) |
| Candidates detected by both (corroborated) | 79 (1.8 %) |
| Gate = MANUAL_REVIEW | 4,445 (99.2 %) |
| Gate = AUTO_CONFIRMED | 35 (0.8 %) |
| Gate = SUPPRESSED (in exported files) | 0 |

**Per-series summary (latest run of each series).**

| Series (last 12 characters of UID) | Runs | Candidates | Median fused confidence | Highest fused confidence | Median score | Highest score | Median volume (cc) | Largest volume (cc) | Most frequent organ labels |
|---|---|---|---|---|---|---|---|---|---|
| …127709527599 | 12 | 155 | 0.40 | 0.65 | 37 | 62 | 0.41 | 59.7 | liver, colon, right middle lobe |
| …139123530285 | 2 | 156 | 0.42 | 0.90 | 41 | 87 | 0.35 | 554.4 | liver, right middle lobe, left lower lobe |
| …353731280664 | 5 | 113 | 0.37 | 0.66 | 33 | 66 | 0.48 | 8,806.9 | right middle lobe, liver, small bowel |
| …734868889384 | 1 | 761 | 0.35 | 0.84 | 27 | 78 | 1.65 | 3,624.1 | unclassified, left upper lobe, liver |
| …157099442826 | 5 | 196 | 0.37 | 0.64 | 33 | 61 | 0.36 | 122.9 | liver, colon, small bowel |

📊 [INSERT TABLE 10.3 and TABLE 10.4: the two tables above.]
📷 [INSERT FIGURE 10.4: Stacked bar chart of candidates per run split by detection source (organ sweep only / seed only / both). Build it from the table in Section 10.1.5 or by re-running the short analysis script in Appendix H.]
📷 [INSERT FIGURE 10.5: Pie chart of gates: MANUAL_REVIEW 99.2 % versus AUTO_CONFIRMED 0.8 %.]

**What these numbers show.**

1. **The detection stage is sensitive but not selective.** A typical abdominal study produces well over a hundred candidates, and almost all (99.2 %) are routed to manual review. Most candidates are small: the median volume is well under 2 cc for every series. A radiologist cannot be expected to examine 150 candidates per study; this is the quantitative evidence behind the report-relevance problem described in Section 10.3.2 and behind the planned false-positive-reduction classifier.
2. **Corroboration is rare and therefore informative.** Only 1.8 % of candidates were found by both paths. Because both paths are independent, agreement is a strong filter, and only 35 candidates in total satisfied the three-condition auto-confirmation rule.
3. **The organ sweep dominates the candidate count.** Almost nine candidates in ten come from the organ-wide sweep. The 2.5 σ outlier threshold within heterogeneous organs such as liver, colon and small bowel (contents, vessels and gas create natural variation) is the most important parameter to tune.
4. **Organ-label distribution reflects tissue heterogeneity,** with liver, colon and small bowel at the top, and lung lobes also appearing in abdominal series (see the next point).
5. **Possible partial-coverage effect.** Several abdominal series contain candidates labelled as lung lobes (for example the right middle lobe). A plausible explanation is partial inclusion of the lung bases in the field of view, giving small fragment masks whose edges contain mixed-density voxels. The minimum-coverage filter described in Section 6.10 was introduced to address this behaviour; the stored runs should be repeated with the final code to confirm the effect has gone. This is a hypothesis from the data, not a verified cause.
6. **Score range.** The observed highest emergency score is 87 in one series, which is above the maximum of 50 stated in the design description of the scoring formula. This probably reflects an earlier version of the scorer in a stored run; the team should re-check the final scorer and either correct the documentation or the code before submission.
7. **The exported files contain no suppressed candidates.** The suppression cascade exists and is tested, but the exported `findings.json` files carry neither a `suppressed` flag nor a reason; either only survivors are exported, or the flag is not exported. This should be confirmed so that suppression counts can be reported in the final results.

**Limitations of this analysis.** Five series, many re-runs, no ground truth. The values describe how many candidates the system produces and where they are routed; they do not say how many are clinically correct.

### 10.1.6 Analysis of the Stored Report Records

The report storage folder holds 36 report records created between August and November 2026 for 17 distinct patient identifiers, all from CT studies. They were analysed with a short script.

| Property | Result |
|---|---|
| Records by month | August 15, September 11, October 7, November 3 |
| Source recorded | `template` for all 36 |
| `validated` flag | False for all 36 |
| Status | 29 draft, 7 signed |
| Protocol recorded | Pancreas in 9 records; not recorded in 27 |
| Length of the findings text (words) | minimum 414, median 585, mean 1,058, maximum 3,123 |
| Non-empty lines in the findings text | median 7, mean 35.4, maximum 111 |
| Records whose findings text contains the four section headers | 16 of 36 (9 of them also contain a COMPARISON section); 20 records store only the findings body without headers |
| Records with a separate non-empty impression field | 0 of 36 |

**Validation failure reasons recorded.** Of the 36 records, 11 failed because a specific small volume (0.656 cc) was missing from the text, 3 because another volume (0.343 cc) was missing, 8 because the organ name "kidney" was missing, 3 because "lung" was missing, 5 because the anomaly type "calcification" was missing, 3 because several small numbers were missing, 2 because section headers were missing, and 1 because the organ name "lower lobe lung left" was missing.

**Interpretation.**

- All stored reports were delivered as **template** reports and none was flagged as validated. This means that in these stored development runs the language-model refinement was never accepted — either it was disabled, or its output failed the validator and the system fell back to the template, exactly as designed. The fallback worked: every study received a complete, factual report. However, it also means that the *benefit* of the language model has not yet been demonstrated in the stored data.
- Most failures are of the type "a small number or an organ name was not found in the text", which is consistent with the validator-versus-template mismatch described in Section 7.4 (for example, a volume of 0.656 cc not printed in the same form). The README records that this mismatch was resolved in the final release (88 passing Phase 3 tests); these records pre-date or do not reflect that state and should be regenerated with the final code before the numbers are quoted as current.
- The median findings text is about 585 words and the maximum is over 3,000 words, with up to 111 non-empty lines. For a single study this is far longer than a focused report, which supports the observation in Section 10.3.2 that the output lists everything.
- Seven of the 36 reports were signed, showing that the sign-and-lock workflow was exercised end to end.

📊 [INSERT TABLE 10.5: the table of record properties and the table of failure reasons.]
📷 [INSERT FIGURE 10.6: Bar chart of findings length (words) per stored report, with the median line.]

> [!IMPORTANT]
> Before submission: regenerate reports for two or three of your test studies with the final code and Ollama running, then update Section 10.1.6 with the new `source` (template or llm), `validated` value and word counts. A result showing `source = llm`, `validated = True` would be a valuable addition to the report.

### 10.1.7 Archive and Data-Handling Results

The `exports` folder holds 19 files with a combined size of about 897 MB, consisting of completed patient archives (named by patient ID, age, sex and timestamp) and several temporary files left from interrupted exports. Archive creation worked for multi-patient succession, from August to October 2026. The temporary files (names beginning `.tmp_patient_…`) indicate that interrupted sessions leave partial archives behind; a clean-up routine for such files is a small, useful improvement.

## 10.2 Discussion

**Overlap of analysis and acquisition.** Because Phase 1 works per slice while the transfer is in progress, the first alerts appear before the scan is complete. The achieved Phase 1 speed leaves enough budget that screening can keep pace with streaming; segmentation is run only after the stream is complete, so that the live view is never slowed.

**Why two paths.** Path A is fast and uses Phase 1 evidence but is limited to what Phase 1 saw. Path B is exhaustive within each organ and independent. Agreement between them is a more reliable signal than either alone, which is why corroboration is the main criterion for auto-confirmation.

**Why deterministic first.** In every comparison the template-only report was safer than a free LLM report. The LLM adds style, not substance. The validator-and-fallback design guarantees that a worst-case LLM failure degrades to a plain but correct report, never to an incorrect one.

**Patient-adaptive thresholds.** Using each organ's own trimmed baseline, instead of fixed population HU ranges, avoids systematic false alarms in naturally dense or lucent organs and makes the system tolerant of contrast phase differences.

**Honest handling of unknowns.** Orientation verification, coverage filtering, unassigned-lesion description and the explicit statement of what cannot be assessed from segmentation all reduce the chance of confident but wrong text.

## 10.3 What Has Not Been Achieved Yet

This section is intentionally direct.

### 10.3.1 No Clinical Verification

PRISM has **not** been evaluated by radiologists or against clinical ground truth on a prospective or retrospective patient cohort. There is no measured sensitivity, specificity, positive predictive value or false-positive rate per scan against expert-labelled data. The false-positive target of below 5 % in the repository is a *design target*. Consequently no claim about diagnostic accuracy, clinical benefit or reduction in time-to-diagnosis in a real hospital can be made; TTFF reduction is a property of the workflow design and the measured processing speed, not a clinically measured outcome.

### 10.3.2 The Report Does Not Yet Prioritise What Matters

In current outputs the report lists **every segmented organ** with its density and volume, and then the anomalies. Radiologists need the opposite emphasis: the answer to the clinical question first, relevant abnormalities next, and normal organs summarised in one line. At present:

- the Findings section can be long even for a normal study;
- the Impression may include incidental or low-importance statistical outliers alongside clinically relevant ones;
- the indication is only used for keyword routing of body systems and does not yet drive what is shown or hidden;
- there is no patient-side or doctor-side preliminary information (symptoms, examination findings, suspected diagnosis) that could focus the report.

This is the most visible shortcoming of the current prototype and the highest-value item of the future work (Chapter 14).

### 10.3.3 The Machine-Learning Stages Are Not Yet Trained

- The **false-positive-reduction classifier** (XGBoost / LightGBM on already-extracted candidate features) is designed but not trained or evaluated; the `fpr_score` field exists in the data model and is passed through unchanged.
- The **report-relevance model** — a learned component that decides which findings are clinically relevant for a given indication — has not been built.
- Scores such as confidence and emergency score are hand-designed formulas, not calibrated probabilities.

### 10.3.4 Algorithm Tuning Is Ongoing

- Thresholds (outlier sigma, IoU, persistence, z-suppress, coverage volumes) were set by design review and unit-test calibration, not by optimisation on a labelled dataset.
- Reference organ volumes are generic adult ranges without age or sex adjustment.
- Phase 1 has no 3D context; metallic artefacts can bias local statistics.
- Phase 1 and Phase 2 use different body-region vocabularies (Section 9.6).
- Five legacy tests fail (Section 9.3).

### 10.3.5 Other Gaps

- MRI-specific analysis is not implemented.
- No PACS/RIS integration or HL7/FHIR interface.
- No image registration, so prior-study comparison lists previous studies but does not compare images.
- No authentication, role management or audit log suitable for a hospital.
- No regulatory work.

📊 [INSERT TABLE 10.2: Two-column "Achieved vs Not yet achieved" summary table for the final slide / viva handout, using Sections 10.1 and 10.3.]

## 10.4 Summary of Findings

PRISM demonstrates that an end-to-end, locally deployable pipeline from DICOM stream to signed draft report is technically feasible with open tools and modest hardware, and that safety can be built into report generation by construction. It does not yet demonstrate clinical accuracy, and its report content still needs to be focused by clinical context and, ideally, by a trained relevance model.


---

# CHAPTER 11: CHALLENGES FACED AND LESSONS LEARNED

| # | Challenge | What happened | How it was resolved | Lesson |
|---|---|---|---|---|
| 1 | Slice order | `InstanceNumber` and physical z disagreed, producing distorted volumes | Sort by `ImagePositionPatient` z; compute spacing from measured positions | Never trust nominal DICOM tags when geometry matters |
| 2 | Repeated Phase 2 launches | `min_slices` acted as a trigger | One-shot `_triggered` guard; `min_slices` made a gate only | A threshold is a gate, not an event |
| 3 | Release race | Association-release fired before queue drained | Five-step ordered handler on its own thread | Concurrency bugs require integration tests |
| 4 | Deadlock on patient change | A reset needed the lock already held | Reentrant lock; asynchronous release worker | Prefer reentrant locks around reset paths |
| 5 | Memory growth | Deep-learning runtime retained memory in-process | Phase 2 as a separate process | Isolate heavy runtimes |
| 6 | IoU of thin boxes | `max − min` gave zero volume for one-voxel boxes | Inclusive bounds `+1` | Discrete grids need inclusive geometry |
| 7 | Ghost organs | Segmentation produced small fragments for unscanned organs | Per-class minimum-coverage volume filter | Whole-body models always output something |
| 8 | Duplicate organ lines | Organs listed twice when statistics were empty | Adapter fix | Test the empty case |
| 9 | Validator vs template drift | 12 failing tests | Shared normalisers; reference-text check | Share one source of truth for formatting |
| 10 | LLM size | 7B model too large and slow for 4 GB GPU | Switch to `llama3.2:3b` with template as the factual base | Match model to hardware and to the job |
| 11 | Orientation uncertainty | Left/right could be wrong in unusual scans | Withhold directional words if unverified | Prefer silence to a confident error |
| 12 | Team coordination | Two sub-teams working in parallel | Frozen JSON contracts and package checklists | Contract-first reduces rework |
| 13 | Report relevance | Report lists everything | Identified as open problem; remedy proposed | Completeness is not the same as usefulness |

---

# CHAPTER 12: ETHICAL, LEGAL AND SAFETY CONSIDERATIONS

## 12.1 Intended Use

PRISM is a research prototype for decision support. It does not diagnose and is not intended for clinical use in its present state. Each generated report carries draft status until a qualified radiologist has reviewed, edited and signed it.

## 12.2 Patient Data and Privacy

All processing, including the language model, runs on local hardware; no image or report is sent to an external service. Test data came from replay series and public or synthetic sources. Patient identifiers entered during demonstrations were test names. Before any use with real data, the project would need consent and ethics-committee approval, de-identification procedures, encryption at rest and in transit, access control and audit logging. In India, the Digital Personal Data Protection Act, 2023 governs the processing of personal digital data, and health data in particular would require careful handling.

## 12.3 Regulatory Position

Software that supports diagnosis is regulated as a medical device in most jurisdictions; in India this falls under the Medical Devices Rules, 2017 administered by CDSCO, and internationally under the software-as-a-medical-device framework. PRISM has not been submitted for any such assessment and should not be described as a certified or approved product.

## 12.4 Automation Bias and Over-Reliance

A system that highlights findings can lead a reader to under-examine the unhighlighted parts. The design reduces this risk by (i) calling Phase 1 output a *triage*, (ii) always providing a manual-review gate rather than auto-closing cases, (iii) listing every organ, and (iv) stating limitations inside the report. The project nevertheless recognises that automation bias can only be measured in a reader study.

## 12.5 Bias and Generalisation

Reference organ volumes are generic adult values and may misjudge children, elderly patients or different populations. The segmentation model's performance depends on the data it was trained on. Both limits must be measured on local data before adoption.

## 12.6 Hallucination Control

The principal safeguard is architectural: facts come from deterministic code; the language model is restricted to phrasing; a validator compares output with the source and a failing output is discarded. This reduces but does not eliminate risk, since a validator can only check what it was written to check.

## 12.7 Dataset Attribution Statement

For the planned false-positive-reduction work, ground-truth annotations will come from public challenge datasets (for example KiTS and LIDC-IDRI) whose labels were produced by clinicians. The team's contribution is the engineering design and evaluation of the classifier using those annotations; no independent medical interpretation is claimed.

---

# CHAPTER 13: LIMITATIONS

1. **No clinical validation** (Section 10.3.1).
2. **Phase 1 is slice-local.** It has no 3D context and no memory of the previous slice, so a vessel curving through the plane can look like an isolated round structure. Cross-slice tracking and Phase 2 mitigate but do not remove this.
3. **Metal artefacts.** Dental fillings, hip prostheses and pacemakers cause streaks that distort local statistics and can mask real findings nearby.
4. **Statistical, not semantic.** Phase 1 cannot tell a bleed from a calcification of similar density; it only reports that the region is unusual.
5. **Diffuse abnormalities** with low local contrast may not satisfy the two-of-four voting rule.
6. **Small but critical lesions** (e.g., a small aneurysm) can receive low confidence because the formula rewards size.
7. **Segmentation limits.** Organ masks are only as good as the model; the intrahepatic biliary tree and many small structures are not segmented. Truncated organs at the scan boundary are under-measured.
8. **Generic reference ranges** without age and sex adjustment.
9. **Prior-study comparison** is by patient ID and filename only.
10. **Approximate sub-location** (bounding-box thirds, not anatomical segments such as Couinaud segments).
11. **CT only in practice;** MRI is accepted at ingestion but not analysed.
12. **Report relevance** — the report includes all organs and is not yet focused on the clinical question.
13. **Performance numbers** come from a limited set of replay studies on one development machine.
14. **Single-site, single-vendor testing;** no multi-scanner validation.

---

# CHAPTER 14: FUTURE ENHANCEMENTS

## 14.1 Clinical-Context-Driven Reporting (Highest Priority)

**Problem.** The report currently enumerates everything; the user wants only what is needed.

**Proposed solution — a Clinical Context Intake stage before the scan.** Two sources of preliminary information would be captured when the CT is ordered, stored with the study and passed to Phase 3:

1. **Patient-side preliminary findings:** presenting complaint, duration, relevant history, previous surgery or known disease, allergies/contrast history, pregnancy status, and any earlier imaging.
2. **First-look by the prescribing (referring) doctor:** examination findings, working diagnosis or differential, and the specific question to be answered by the CT ("rule out appendicitis", "assess kidney stone", "look for intracranial bleed").

**How it would be used.**

- Map the structured context to a set of **relevant organ systems and finding types** (a generalisation of the existing indication-keyword routing).
- Produce a **focused report**: *Clinical question → Direct answer → Relevant findings (detailed) → Other significant incidental findings (brief) → "Remaining organs unremarkable" (one summarised line with a collapsible appendix of per-organ values).*
- Keep a **safety net**: any high-confidence or emergency-level finding is always shown, even when outside the clinical question, flagged as "incidental".
- Show the radiologist what was filtered and allow one-click expansion, so nothing is hidden irreversibly.

📷 [INSERT FIGURE 14.1: Mock-up of the proposed intake form (patient complaints + referring doctor's first impression + clinical question). Draw in Figma/PowerPoint.]
📷 [INSERT FIGURE 14.2: Before/after mock-up of the report: current "all organs" layout vs proposed "question-first" layout.]

## 14.1A Trained Abnormality Detection (Closing the Gap with Products Like qER)

The largest technical gap between PRISM and commercial triage products is that PRISM detects statistical anomalies rather than named findings learned from labels. A practical path to close it, without abandoning the existing architecture:

1. **Choose one target finding first** (for example intracranial haemorrhage on head CT, or kidney tumour on abdominal CT) rather than all abnormalities.
2. **Use public expert-labelled data:** RSNA Intracranial Hemorrhage Detection (head CT, slice labels), CQ500 (head CT with radiologist reads), KiTS23 (kidney tumours), LiTS (liver lesions), LIDC-IDRI (lung nodules).
3. **Train a detector or segmenter** with nnU-Net on Kaggle or Colab GPUs, using the team's originally planned dual-GPU setup, or fine-tune a pretrained network.
4. **Plug it into Phase 2 as a third path (Path C)**, alongside the statistical paths; its outputs become `Candidate` objects with a named `anomaly_type` and a learned probability, and corroboration with Paths A and B adds confidence.
5. **Measure** sensitivity, specificity, AUROC and FROC against the held-out labels, then against a radiologist on local data.
6. **Keep the statistical paths** as a safety net for findings the trained model was never taught, which is the original strength of PRISM.

This would turn PRISM from a statistical screener into a hybrid system: trained models for known, high-priority findings and statistics for the unexpected.

## 14.2 Machine-Learning Report-Relevance Model

Once the intake data and a set of radiologist-edited reports exist, a supervised model can learn which findings radiologists keep, move or delete for a given indication. Inputs: indication text embedding, organ, size, density, confidence, corroboration, gate, location. Output: relevance score and section placement (Impression, Findings, Incidental, Omit). Radiologists' edits in the report studio already provide a natural source of training signal: every deletion or reordering can be logged (with consent) as a label. Until enough labels exist, a rule-based relevance map is the pragmatic first step.

## 14.3 False-Positive-Reduction Classifier

Train XGBoost or LightGBM on the features already produced (mean, minimum, maximum, standard deviation of HU; volume; long and short axes; sphericity; sub-location; adjacent structures; field-of-view-edge flag; organ; patient age and sex) to estimate a true-positive probability, `fpr_score`. Evaluate with public datasets by IoU against annotated masks: KiTS (kidney), LiTS (liver) and LIDC-IDRI (lung). Report AUROC, sensitivity at 2 false positives per scan, percentage reduction in false positives and the rate of real findings wrongly suppressed. Proposed targets: AUROC above 0.85, sensitivity above 0.80 at 2 FP/scan, FP reduction above 40 %, and false-negative suppression below 5 %. A self-supervised proxy label is also possible: candidates lying wholly inside organ regions that segmentation labels normal can be treated as pseudo-negatives.

## 14.4 Clinical Verification Study

Design a retrospective study with a radiologist: collect de-identified CT studies with approved consent, have the radiologist review PRISM outputs and mark each finding as true, false or irrelevant, and have a second reader for agreement (Cohen's kappa). Measure sensitivity, specificity, per-scan false positives, and report editing effort (time and number of edits). Follow with a reader study measuring time-to-report with and without PRISM, and a prospective pilot after ethics approval.

## 14.5 Algorithm Calibration

Replace hand-set thresholds with values tuned on labelled data using cross-validation: outlier sigma, IoU threshold, persistence length, z-suppress, coverage volumes and the confidence fusion weights. Calibrate emergency score and confidence so that they correspond to observed probabilities (isotonic or Platt calibration). Unify region vocabularies between phases and use region agreement as a proper accuracy metric.

## 14.6 Improved Phase 1

Add short-term temporal context (the previous few slices) to the baseline; adaptive handling of metal artefacts; contrast-phase detection; and a lightweight learned slice-level classifier trained to rank statistical alerts. Retire or update the five legacy nodule tests.

## 14.7 Anatomical and Clinical Content

Age- and sex-adjusted organ reference volumes; Couinaud segment and lung-lobe assignment; structured measurement conventions (e.g., RECIST-style longest diameter); structured findings coded with RadLex or SNOMED-CT; automated image registration for true prior-study comparison and interval-change measurement.

## 14.8 MRI Support

Create MRI-specific pipelines: sequence detection (T1, T2, FLAIR, DWI), intensity normalisation (since MRI has no absolute scale like HU), and an MRI segmentation model. The `Modality` routing already provides the entry point.

## 14.9 Interoperability and Security

Integrate with PACS and RIS using DICOM Query/Retrieve, MWL, DICOMweb and HL7/FHIR; write the final report back as DICOM Structured Report or encapsulated PDF; add user authentication, role-based access, tamper-evident audit logs and encryption.

## 14.10 Better Language Component

Evaluate small medical-domain models in the same 3–4 B class, add multilingual output (for regions where reports are shared in regional languages), and extend the validator to check laterality, organ names and negation (for example, "no" versus "a").

## 14.11 3D and Visual Tools

Interactive linked views (axial/coronal/sagittal plus 3D), measurement tools, lesion tracking over time, and exporting segmentation overlays as DICOM-SEG.

## 14.12 Roadmap Summary

| Priority | Item | Effort | Dependency |
|---|---|---|---|
| 1 | Clinical context intake and question-first report | Medium | None (can start now) |
| 2 | Clinical verification study | High | Ethics approval, radiologist |
| 3 | FPR classifier | Medium | Public datasets, labels |
| 4 | Report-relevance model | Medium–High | Edited reports, consented logs |
| 5 | Threshold calibration | Medium | Labelled data |
| 6 | PACS/RIS integration, security | High | Hospital IT |
| 7 | MRI pipelines | High | New models and data |

📊 [INSERT TABLE 14.1: the roadmap table above.]

---

# CHAPTER 15: CONCLUSION

This project set out to show that a CT screening and reporting workflow can begin while the scan is still arriving and can end with a numerically faithful draft that a radiologist can edit and sign. That has been achieved at the level of an engineering prototype. PRISM receives a live DICOM stream; screens each slice on a CPU in tens of milliseconds; assembles a correctly ordered volume; segments 104 structures; derives patient-adaptive organ baselines; combines slice-level and organ-level evidence by corroboration; suppresses known benign patterns with auditable reasons; assigns a transparent routing gate; and generates a four-section report in which every number can be traced and a language model cannot change a fact. The surrounding software — viewer, report studio, archiving, installers and shutdown logic — makes the system usable end to end on Windows, Linux and macOS, and the automated test suite documents the behaviour of its components.

The project is equally clear about its boundaries. There has been no clinical verification; no sensitivity or specificity against expert ground truth has been measured; thresholds are designed rather than learned; the false-positive-reduction model is yet to be trained; and the report still lists everything rather than prioritising what answers the clinical question. The next logical step is to capture preliminary patient information and the referring doctor's first impression at order time and use it to focus the report, then to validate the system with radiologists. With those steps, PRISM can move from a technical demonstration toward a tool that is genuinely useful at the point of care. We regard the architecture decisions — separating triage from diagnosis, contract-first interfaces, deterministic-first reporting with validated language assistance, and human sign-off — as the most durable outcome of the project.

---

# REFERENCES

*(IEEE style. Keep only the ones you actually cite in the text, and number them in order of first appearance. Verify page numbers against the source when finalising.)*

[1] G. N. Hounsfield, "Computerized transverse axial scanning (tomography): Part 1. Description of system," *British Journal of Radiology*, vol. 46, no. 552, pp. 1016–1022, 1973.

[2] National Electrical Manufacturers Association, *Digital Imaging and Communications in Medicine (DICOM) Standard, PS3*. [Online]. Available: https://www.dicomstandard.org

[3] D. Mason et al., *pydicom* and *pynetdicom* documentation. [Online]. Available: https://pydicom.github.io

[4] O. Ronneberger, P. Fischer, and T. Brox, "U-Net: Convolutional networks for biomedical image segmentation," in *Proc. MICCAI*, 2015, pp. 234–241.

[5] F. Isensee, P. F. Jaeger, S. A. A. Kohl, J. Petersen, and K. H. Maier-Hein, "nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation," *Nature Methods*, vol. 18, pp. 203–211, 2021.

[6] J. Wasserthal et al., "TotalSegmentator: Robust segmentation of 104 anatomic structures in CT images," *Radiology: Artificial Intelligence*, vol. 5, no. 5, e230024, 2023.

[7] P. J. Rousseeuw and C. Croux, "Alternatives to the median absolute deviation," *Journal of the American Statistical Association*, vol. 88, no. 424, pp. 1273–1283, 1993.

[8] W. E. Lorensen and H. E. Cline, "Marching cubes: A high resolution 3D surface construction algorithm," *ACM SIGGRAPH Computer Graphics*, vol. 21, no. 4, pp. 163–169, 1987.

[9] S. van der Walt et al., "scikit-image: image processing in Python," *PeerJ*, vol. 2, e453, 2014.

[10] T. Chen and C. Guestrin, "XGBoost: A scalable tree boosting system," in *Proc. ACM SIGKDD*, 2016, pp. 785–794.

[11] S. G. Armato III et al., "The Lung Image Database Consortium (LIDC) and Image Database Resource Initiative (IDRI): A completed reference database of lung nodules on CT scans," *Medical Physics*, vol. 38, no. 2, pp. 915–931, 2011.

[12] N. Heller et al., "The KiTS19 challenge data: 300 kidney tumor cases with clinical context, CT semantic segmentations, and surgical outcomes," arXiv:1912.01054, 2019. (Also the KiTS23 challenge: https://kits-challenge.org)

[13] P. Bilic et al., "The Liver Tumor Segmentation Benchmark (LiTS)," *Medical Image Analysis*, vol. 84, 102680, 2023.

[14] A. Grattafiori et al., "The Llama 3 herd of models," arXiv:2407.21783, 2024.

[15] Ollama project, *Ollama documentation*. [Online]. Available: https://ollama.com

[16] S. Ramírez, *FastAPI documentation*. [Online]. Available: https://fastapi.tiangolo.com

[17] Meta Platforms, *React documentation*; Vite and Three.js documentation. [Online]. Available: https://react.dev, https://vitejs.dev, https://threejs.org

[18] Government of India, *The Digital Personal Data Protection Act, 2023*; and *Medical Devices Rules, 2017* (CDSCO).

[19] United Nations, *Transforming our World: The 2030 Agenda for Sustainable Development*, 2015.

[20] U.S. Food and Drug Administration, 510(k) Premarket Notification K200921, Qure.ai qER. [Online]. Available: https://510k.innolitics.com/search/K200921 ; and Qure.ai, "qER – the globally proven algorithm for head CTs." [Online]. Available: https://www.qure.ai

[Add any additional papers your teammates read — for instance, papers on CT haemorrhage triage or on LLM report generation — only if you have actually read them.]

---

# APPENDICES

## Appendix A – Repository Structure

```
MAJOR-PROJECT-PRISM/
├── orchestrator.py            End-to-end orchestrator
├── install_prism.ps1 / .sh    Installers
├── start_prism.ps1 / .sh      Start-up scripts
├── schemas/                   Frozen contracts (JSON + candidate.py)
├── phase1_ingestion/          Listener, buffer, HU transform, triage engine,
│                              accumulator, tracker, archive, WebSocket server, emulator
├── phase2_segmentation/       Volume builder, segment runner, baseline, region detector,
│                              seed clusterer, organ sweep, merger, scorer, adapter, anatomy context
├── phase3_reporting/          Template engine, LLM service, validator, prompts, storage, API
└── prism-react/               React front-end (viewer, generate, reports, report studio)
```

## Appendix B – Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| DICOM_PORT | 11112 | DICOM C-STORE listener |
| WS_PORT | 8001 | WebSocket and control API |
| PHASE3_ENABLED | true | Auto-trigger Phase 3 after Phase 2 |
| PHASE3_URL | http://127.0.0.1:8005/api/v1/generate-report | Reporting endpoint |
| PHASE3_PORT | 8005 | Reporting service port |
| OLLAMA_HOST | http://127.0.0.1:11434 | Local LLM server |
| OLLAMA_MODEL | llama3.2:3b | Phrasing model |
| OLLAMA_TEMPERATURE | 0.2 | Determinism |
| OLLAMA_TIMEOUT | 120 | Seconds |
| OLLAMA_AUTO_PULL | true | Download model if missing |
| SKIP_LLM | false | Force template-only output |
| REPORTS_DIR | ./storage/reports | Report storage |

## Appendix C – Sample Triage Result Payload

[Paste the JSON example from README Section 10 (slice 42, "IMMEDIATE ALERT", score 85, two findings) or a real one copied from the WebSocket log.]

## Appendix D – Sample Structured Findings and Report

[Paste one of the files in `phase3_reporting/sample_data/` (`single_lesion.json`, `multi_organ.json`, `normal_case.json`, `multi_lesion.json`) and the report generated from it. Use a test patient only.]

## Appendix E – Installation and Running Guide (Summary)

1. Clone the repository and run `install_prism.ps1` (Windows) or `./install_prism.sh` (Linux/macOS).
2. Run `start_prism.ps1` or `./start_prism.sh`; the browser opens at the dashboard.
3. Click **New Report**, enter Patient ID, Name, Age and Sex, choose a sample series and replay speed, and press **Start Scan**.
4. Watch live alerts; when streaming ends Phase 2 and Phase 3 run automatically and the draft report opens.
5. Edit, sign, export PDF, then press **Archive & Close** to finish the patient.

## Appendix F – Glossary

*HU* — Hounsfield Unit, the CT density scale. *Triage* — rapid prioritisation. *Corroborated* — found independently by both detection paths. *Gate* — routing decision (suppressed / auto-confirmed / manual review). *IoU* — overlap measure between two regions. *TTFF* — time-to-first-finding.

## Appendix G – Team Contribution Summary

[Table: member, phase, modules, key tasks, percentage contribution if your college requires it.]

## Appendix H – Analysis Script Used for Section 10.1.5 and 10.1.6

The following short Python script reproduces the stored-run statistics. Run it from the project root and paste the output into your results chapter.

```python
import json, glob, collections, statistics

# Phase 2 candidates
gate, detected = collections.Counter(), collections.Counter()
per_run = []
for f in sorted(glob.glob('phase2_work/run_*/**/findings.json', recursive=True)):
    d = json.load(open(f, encoding='utf-8'))
    fs = d['findings']
    per_run.append(len(fs))
    for c in fs:
        gate[c.get('gate')] += 1
        detected[tuple(c.get('detected_by') or [])] += 1
print('runs', len(per_run), 'median candidates', statistics.median(per_run))
print(gate)
print(detected)

# Phase 3 reports
rows = [json.load(open(f, encoding='utf-8')) for f in glob.glob('phase3_reporting/storage/reports/*.json')]
print(collections.Counter(r['source'] for r in rows))
print(collections.Counter(r['validated'] for r in rows))
print(collections.Counter(r['status'] for r in rows))
words = [len((r.get('findings') or '').split()) for r in rows]
print(min(words), statistics.median(words), max(words))
```

## Appendix I – Requirement Traceability Matrix

| Requirement | Implemented in | Verified by |
|---|---|---|
| FR-1 DICOM receive | `dicom_listener.py` | Tag-extraction tests; replay runs |
| FR-2 Reorder and gap handling | `slice_buffer.py` | Buffer tests; scenario S2, S3 |
| FR-3 HU conversion | `hu_transform.py` | HU tests |
| FR-4 Slice screening | `triage_screen.py`, `triage_config.py` | Triage tests (see known failures); live runs |
| FR-5 Real-time display | `ws_server.py`, `LiveViewer.jsx` | Manual scenario S1 |
| FR-6 Volume assembly | `volume_accumulator.py`, `volume_builder.py` | T2, T6, T7 |
| FR-7 One-shot trigger | `volume_accumulator.py`, `pipeline.py` | T3, T4, T5 |
| FR-8 Baselines and region | `organ_baseline.py`, `region_detector.py` | T10–T12 |
| FR-9 Two-path candidates and merge | `seed_clusterer.py`, `organ_sweep.py`, `candidate_merger.py` | T13–T18 |
| FR-10 Suppression with reasons | `candidate_merger.py` (clinical filter) | T19–T21 |
| FR-11 Traceable report | `template_engine.py`, `validator.py` | Phase 3 suite (88) |
| FR-12 Edit, sign, lock, PDF | `ReportDetail.tsx`, `SignaturePad.tsx`, `pdfGenerator.ts` | Scenarios S8, S9 |
| FR-13 Archive, multi-patient | `dicom_archive.py`, `ws_server.py` | Scenario S4; exports folder |
| FR-14 Clinical indication | DICOM tag capture, `Generate.tsx` | Enrichment tests |

## Appendix J – Risk Register

| Risk | Likelihood | Impact | Mitigation in the project | Residual action |
|---|---|---|---|---|
| Too many candidates overwhelm the reader | High (observed) | High | Gate, suppression cascade | FPR classifier; relevance model |
| LLM changes a number | Medium | Very high | Validator with fallback | Extend checks to laterality and negation |
| Wrong left/right wording | Low | Very high | Orientation verification; withhold if unsure | Test on unusual positions |
| Segmentation failure or timeout | Medium | Medium | Separate process; dynamic timeout; ingestion continues | Retry and user message |
| Missing slices | Medium | Medium | Gap detection; volume QC | Request re-scan prompt |
| Misuse as a diagnosis | Medium | Very high | Draft status, disclaimers, human sign-off | Training for users |
| Patient data exposure | Low (local) | High | Local-only processing | Encryption, access control |
| Over-reliance on automation | Medium | High | Manual-review default | Reader study |
| Scanner or protocol variation | High | Medium | HU-based, patient-adaptive thresholds | Multi-site testing |

## Appendix K – Possible Viva Questions and Suggested Answers

0. **Is PRISM an AI / deep-learning system?** Partly, and we state it precisely. It uses two pretrained AI models: TotalSegmentator (deep learning) for organ segmentation and `llama3.2:3b` for phrasing. We trained no model. The abnormality detection itself is classical statistics and rules, not learned, unlike products such as Qure.ai qER, which train a network per finding on expert labels.
1. **Why did you not use deep learning in Phase 1?** Because Phase 1 must run on a CPU in under 50 ms per slice and detect unknown abnormalities; pathology-specific networks need GPUs, are brittle against scanner variation, and detect only what they were trained on. Deep learning is used where it adds most value, in organ segmentation.
2. **Is PRISM a diagnostic tool?** No. It is a triage and drafting aid. A radiologist reviews, edits and signs every report.
3. **How do you prevent the language model from hallucinating?** Facts are produced by deterministic code; the model may only rephrase; a validator checks mandatory facts and rejects any number not present in the reference; on failure the system uses the template report.
4. **What is the accuracy of the system?** Clinical accuracy has not been measured. We measured speed and tested software behaviour. Accuracy requires expert-labelled data, which is the first item of future work.
5. **Why are there so many candidates per study?** The detection stage is deliberately sensitive; our stored runs show a median of 155 candidates per study with 99.2 % sent to manual review. This motivated the false-positive-reduction classifier and the context-driven, question-first report.
6. **What is corroboration?** A finding detected independently by Phase 1 (2D seeds) and by the organ-wide 3D sweep, matched by bounding-box IoU of at least 0.3.
7. **Why sort by ImagePositionPatient instead of InstanceNumber?** Instance number is an acquisition counter that may not match physical order; using it produces distorted volumes.
8. **Why separate processes for segmentation?** Memory isolation and fault containment.
9. **Why `llama3.2:3b` instead of a larger model?** It fits in 4 GB of GPU memory, gives 2–3 s generation, and the facts come from the template, so a larger model adds little.
10. **What if the LLM server is down?** The service falls back to the template report; the `SKIP_LLM` switch forces this.
11. **What does the Hounsfield scale give you?** A physical, scanner-independent intensity, so the same thresholds apply across manufacturers.
12. **How do you handle a new patient while another is open?** The patient-change check resets buffers and accumulator under a reentrant lock; archiving zips the old patient's data.
13. **What are the main limitations?** No clinical validation; slice-local screening; generic reference ranges; no PACS integration; report currently lists all organs.
14. **What will you do next?** Capture preliminary patient and referring-doctor information, produce a question-first report, train the false-positive classifier on public datasets, calibrate thresholds, and run a radiologist verification study.
15. **How is privacy protected?** Everything, including the language model, runs locally; no cloud calls.

## Appendix L – Use-Case Descriptions

**UC-1 Screen a live scan.** *Actor:* radiologist or technologist. *Precondition:* services running, patient data entered. *Main flow:* start scan → slices stream → alerts appear with scores → stream completes. *Alternative:* a slice is corrupt → it is rejected and the stream continues. *Postcondition:* volume exported once.

**UC-2 Generate a draft report.** *Actor:* system. *Main flow:* Phase 2 completes → findings are posted to the reporting service → template report is created → optional phrasing pass → validator → draft stored → viewer opens the draft. *Alternative:* LLM unavailable or rejected → template report.

**UC-3 Review and sign.** *Actor:* radiologist. *Main flow:* read the draft → edit findings and impression → draw signature → sign and finalise → inputs lock → export PDF. *Alternative:* need to correct → Edit Report → re-sign.

**UC-4 Close the patient record.** *Actor:* radiologist. *Main flow:* archive and close → ZIP created → memory cleared → ready for next patient.

**UC-5 Add clinical indication.** *Actor:* radiologist. *Main flow:* type the clinical question on the Generate page → it overrides the header value in the report.

---

*End of report text.*
