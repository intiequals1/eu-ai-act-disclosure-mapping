# Technical Disclosure Elements

## DE-004 – System Purpose Declaration

**Category:** Technical Documentation
**Source Article:** Annex IV, Section 1
**Legal Text:**
> A general description of the AI system including its intended purpose and the persons developing, deploying or using the system shall be provided.
**Technical Translation:**
Document system purpose, end-users, and stakeholder roles in a structured format.
**Disclosure Format:** `system_overview.md`
**Evidence Type:** Text document
**Mandatory:** Yes
**Risk Level Applicability:** High-risk only
**Reusability:** Generic
**Review Frequency:** Each major version
**Crosswalk Tags:** ISO 42001.4.1, OECD.AI.1.1

---

## DE-005 – Risk Control Process Overview

**Category:** Risk Management
**Source Article:** Article 9
**Legal Text:**
> High-risk AI systems shall be developed and implemented on the basis of a risk management system.
**Technical Translation:**
Define a documented risk workflow, including detection triggers, mitigation strategies, and responsible roles.
**Disclosure Format:** `risk_control_flowchart.svg`
**Evidence Type:** Process map or flowchart
**Mandatory:** Yes
**Risk Level Applicability:** High-risk only
**Reusability:** Generic
**Review Frequency:** Each system update
**Crosswalk Tags:** ISO 31000, NIST RMF

---

## DE-006 – Human Oversight Intervention Log

**Category:** Human Oversight
**Source Article:** Article 14
**Legal Text:**
> High-risk AI systems shall be designed and developed in such a way that natural persons can effectively oversee the AI system.
**Technical Translation:**
Maintain structured audit logs of human interventions during AI system operation, capturing timestamp, context, and user identity.
**Disclosure Format:** `intervention_log.csv`
**Evidence Type:** Structured log file
**Mandatory:** Yes
**Risk Level Applicability:** High-risk only
**Reusability:** Domain-specific
**Review Frequency:** Continuous logging
**Crosswalk Tags:** ISO 42001.7.4.2, OECD.AI.2.2

---

## DE-007 – AI Transparency and Labelling Record

> Draft. The legal summaries are paraphrases and have not yet been checked against the official text. Not legal advice.

**Category:** Transparency
**Source Article:** Article 50
**Legal Summary (paraphrase, not a quotation):**
> People shall be told when they interact with an AI system, when content is artificially generated or manipulated in the cases covered, and when emotion recognition or biometric categorisation is used on them. Synthetic output shall be marked in a machine-readable format.

**Technical Translation:**
For each AI system or published content item, record which paragraph applies, who is responsible, how the notice or marking is implemented, where it appears, and why an exception is used, if any.
**Disclosure Format:** `ai_transparency_record.md`, template: [AI_Transparency_Record_Template.md](../4_Templates_and_Tools/AI_Transparency_Record_Template.md)
**Evidence Type:** Structured record with screenshot or file check
**Mandatory:** Yes, where one of the paragraphs below applies
**Risk Level Applicability:** Systems and uses covered by Art. 50, independent of the high-risk class
**Reusability:** Generic
**Review Frequency:** Each release and each new content type
**Crosswalk Tags:** none yet

| Paragraph | Who | What to show | Main exceptions (shortened) |
|---|---|---|---|
| 50(1) | Provider of a system that interacts directly with people | Notice that the person is dealing with an AI system | Obvious from the context; certain law enforcement uses |
| 50(2) | Provider of a system that generates audio, image, video or text | Machine-readable marking, detectable as AI-generated or manipulated | Assistive function for standard editing; input not substantially altered; certain law enforcement uses |
| 50(3) | Deployer of emotion recognition or biometric categorisation | Information to the people exposed to it | Certain law enforcement uses |
| 50(4), deep fakes | Deployer | Disclosure that image, audio or video is artificially generated or manipulated | Reduced form for evidently artistic, creative, satirical or fictional works; certain law enforcement uses |
| 50(4), text | Deployer who publishes text to inform the public on matters of public interest | Disclosure that the text is artificially generated or manipulated | Human review or editorial control, with a person or organisation holding editorial responsibility; certain law enforcement uses |

Under 50(5), the information for people in paragraphs 1 to 4 has to be clear and distinguishable, given at the latest at the first interaction or exposure, and accessible.

**Application dates (from secondary sources, to be checked):** 2 August 2026. For 50(2) and systems placed on the market before that date: 2 December 2026.

---
