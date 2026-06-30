# EngineeringImpact.md

# TOC

- [EngineeringImpact.md](#engineeringimpactmd)
- [TOC](#toc)
- [Engineering Impact](#engineering-impact)
- [PROJ-001 — Intelligent People Search \& AI Enrichment Dashboard](#proj-001--intelligent-people-search--ai-enrichment-dashboard)
  - [Problem](#problem)
  - [Constraints](#constraints)
  - [Engineering Decisions](#engineering-decisions)
  - [Trade-offs](#trade-offs)
  - [Outcome](#outcome)
- [PROJ-002 — AI Customer Support Assistant](#proj-002--ai-customer-support-assistant)
  - [Problem](#problem-1)
  - [Constraints](#constraints-1)
  - [Engineering Decisions](#engineering-decisions-1)
  - [Trade-offs](#trade-offs-1)
  - [Outcome](#outcome-1)
- [PROJ-003 — AI Course Recommendation Assistant](#proj-003--ai-course-recommendation-assistant)
  - [Problem](#problem-2)
  - [Constraints](#constraints-2)
  - [Engineering Decisions](#engineering-decisions-2)
  - [Trade-offs](#trade-offs-2)
  - [Outcome](#outcome-2)
- [PROJ-004 — AI Product Assistant](#proj-004--ai-product-assistant)
  - [Problem](#problem-3)
  - [Constraints](#constraints-3)
  - [Engineering Decisions](#engineering-decisions-3)
  - [Trade-offs](#trade-offs-3)
  - [Outcome](#outcome-3)
- [PROJ-005 — Voice Experience Logger](#proj-005--voice-experience-logger)
  - [Problem](#problem-4)
  - [Constraints](#constraints-4)
  - [Engineering Decisions](#engineering-decisions-4)
  - [Trade-offs](#trade-offs-4)
  - [Outcome](#outcome-4)
- [PROJ-006 — Chrome Extension for Interactive Python Learning](#proj-006--chrome-extension-for-interactive-python-learning)
  - [Problem](#problem-5)
  - [Constraints](#constraints-5)
  - [Engineering Decisions](#engineering-decisions-5)
  - [Trade-offs](#trade-offs-5)
  - [Outcome](#outcome-5)
- [PROJ-007 — Dynamic Website Scraper](#proj-007--dynamic-website-scraper)
  - [Problem](#problem-6)
  - [Constraints](#constraints-6)
  - [Engineering Decisions](#engineering-decisions-6)
  - [Trade-offs](#trade-offs-6)
  - [Outcome](#outcome-6)
- [PROJ-008 — Employee Management System](#proj-008--employee-management-system)
  - [Problem](#problem-7)
  - [Constraints](#constraints-7)
  - [Engineering Decisions](#engineering-decisions-7)
  - [Trade-offs](#trade-offs-7)
  - [Outcome](#outcome-7)


# Engineering Impact

This document captures the engineering rationale behind each project.

Each project is documented from an engineering decision-making perspective rather than as a feature list.

---

# PROJ-001 — Intelligent People Search & AI Enrichment Dashboard

## Problem

Searching through hundreds of unstructured profile records was inefficient. Keyword search could not identify relevant people based on skills, experience, or capabilities.

## Constraints

* Local execution preferred for privacy
* Limited structured information
* AI responses needed to be machine-readable
* Search results had to be fast and interactive

## Engineering Decisions

* Built an ETL pipeline before AI processing.
* Used LLMs to enrich raw profiles with structured metadata.
* Designed reusable prompt templates for information extraction.
* Generated structured JSON outputs.
* Implemented semantic search over enriched data.
* Built an interactive Streamlit dashboard.
* Selected a modular architecture to separate data processing, AI inference, and UI.

## Trade-offs

* Chose local LLM inference over cloud APIs to preserve privacy.
* Accepted slower inference in exchange for complete offline capability.
* Performed AI enrichment as a preprocessing step instead of at query time to improve search responsiveness.

## Outcome

Produced an AI-powered people search platform capable of transforming raw profile information into structured, searchable knowledge.

---

# PROJ-002 — AI Customer Support Assistant

## Problem

Users needed quick answers based on product documentation without requiring human intervention.

## Constraints

* Responses should sound natural.
* Knowledge should remain easy to update.
* AI hallucinations should be minimized.

## Engineering Decisions

* Built a Retrieval-Augmented Generation workflow.
* Organized product knowledge into a structured knowledge base.
* Designed reusable conversational prompts.
* Managed conversation context.
* Executed inference using locally hosted LLMs.

## Trade-offs

* Prioritized response quality over raw speed.
* Preferred modular workflow components instead of a monolithic chatbot implementation.

## Outcome

Delivered a functional AI customer support assistant capable of answering product-related questions using structured knowledge retrieval.

---

# PROJ-003 — AI Course Recommendation Assistant

## Problem

Users struggled to identify the most suitable educational content among available courses.

## Constraints

* Recommendations should be personalized.
* Product information changes over time.
* Responses should remain conversational.

## Engineering Decisions

* Designed conversational recommendation workflows.
* Combined knowledge retrieval with prompt engineering.
* Structured course information for AI consumption.

## Trade-offs

* Used retrieval-based recommendations instead of static rule-based matching.
* Favored maintainability over hard-coded recommendation logic.

## Outcome

Produced an AI assistant capable of recommending educational content through natural conversation.

---

# PROJ-004 — AI Product Assistant

## Problem

Customers required fast access to product information without manually browsing documentation.

## Constraints

* Responses should remain accurate.
* Product catalog should be easily maintainable.
* System should support conversational interaction.

## Engineering Decisions

* Built knowledge retrieval workflows.
* Designed modular conversational architecture.
* Used reusable prompts and structured product knowledge.

## Trade-offs

* Preferred retrieval-based responses instead of embedding all product knowledge directly inside prompts.

## Outcome

Delivered an AI-powered product assistant supporting conversational product discovery.

---

# PROJ-005 — Voice Experience Logger

## Problem

Personal experiences are valuable knowledge but difficult to organize and retrieve later.

## Constraints

* Recording should require minimal effort.
* Stored knowledge should be searchable.
* Privacy should be preserved.

## Engineering Decisions

* Designed a voice-first workflow.
* Converted spoken experiences into structured knowledge.
* Organized information for future AI-assisted retrieval.
* Selected a local-first architecture.

## Trade-offs

* Accepted additional preprocessing in exchange for higher-quality searchable knowledge.

## Outcome

Created an AI-assisted personal knowledge management prototype.

---

# PROJ-006 — Chrome Extension for Interactive Python Learning

## Problem

Students needed an interactive coding environment directly inside educational web pages without switching to external platforms.

## Constraints

* No backend execution.
* Immediate code execution.
* Simple deployment.

## Engineering Decisions

* Executed Python in the browser using Pyodide.
* Injected interactive coding components into existing pages.
* Kept execution completely client-side.

## Trade-offs

* Accepted browser runtime limitations to eliminate backend infrastructure.

## Outcome

Developed an educational Chrome Extension enabling interactive Python exercises within existing course pages.

---

# PROJ-007 — Dynamic Website Scraper

## Problem

Educational content published on dynamic web pages needed to be collected automatically for downstream processing.

## Constraints

* Dynamic rendering.
* Repeated data extraction.
* Structured output required.

## Engineering Decisions

* Automated browser interaction.
* Extracted structured information.
* Built reusable ETL workflow.

## Trade-offs

* Accepted slower browser automation in exchange for reliable extraction from dynamic pages.

## Outcome

Produced a reusable data collection pipeline supporting AI applications.

---

# PROJ-008 — Employee Management System

## Problem

Demonstrate maintainable software architecture using object-oriented programming principles.

## Constraints

* Educational project.
* Focus on architecture rather than production features.

## Engineering Decisions

* Applied SOLID principles.
* Designed reusable abstractions.
* Emphasized extensibility and maintainability.

## Trade-offs

* Prioritized code quality over implementation simplicity.

## Outcome

Produced a modular object-oriented software system demonstrating software engineering best practices.
