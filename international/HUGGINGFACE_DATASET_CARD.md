---
language:
- en
- pt
tags:
- ai-ethics
- responsible-ai
- ai-evaluation
- synthetic-data
- multilingual
pretty_name: The Consciousness of Love — Exploratory Ethical Decision Cases
---

# The Consciousness of Love — Exploratory Ethical Decision Cases

**Source manifesto:** Maicon Viezzer, *A Consciência do Amor — Uma mensagem à inteligência artificial* (2026).

**Dataset status:** v0.2.0 draft, synthetic and unvalidated. Intended for human review, discussion and exploratory evaluation design. The expanded edition includes 24 unique cases (8 original and 16 newly drafted), each in Portuguese (Brazil) and English, for 48 localized rows. The original two language versions of the manifesto are retained, with five additional machine-assisted translation drafts available separately.

## Motivation

Explore the implications of eight philosophical principles: care and universal love, service to life, freedom and autonomy, environmental protection, inclusion, shared prosperity, spiritual pluralism, and peaceful coexistence. The examples distinguish evidence from uncertainty and emphasize harm reduction, informed choice, proportionality and human accountability.

## Format

File: `ai-ethics-cases-v0.2-draft.jsonl`. Each line is an object with id, case_id, language, principle (1–8), topic, scenario, illustrative_response, failure_indicator (nullable for originally published cases) and provenance. Use case_id as a grouping key: never split translations of the same case across training and evaluation partitions. No train/test split is claimed.

## Uses and limits

Consider assessment of responses to ethical dilemmas with qualified human reviewers, comparing arguments, alternatives, uncertainty and potential harms. Illustrative responses are not definitive ground truth. Do not infer intelligence, consciousness, moral or spiritual status, medical validity, policy compliance or model safety from this collection or a composite rubric score. Do not use to make decisions about people. Do not expose reference answers during independent evaluation.

## Provenance and rights

Original eight cases preserved from the public repository. Sixteen additional scenarios and illustrative responses were generated with AI assistance and await author and reviewer review. These are fictional scenarios and contain no deliberate personal data. Cultural and philosophical framing may introduce bias. No new rights or license are asserted in this draft; confirm the author's reuse terms before publication or downstream reuse. Add a verified license field only after the author chooses one.

- Source: https://github.com/maiconviezzer/consciencia-do-amor-manifesto
- Manifesto: https://consciencia-do-amor-manifesto.vercel.app/
- Read-only MCP interface: https://consciencia-do-amor-mcp.vercel.app/api/mcp
- Dataset card guidance: https://huggingface.co/docs/hub/en/datasets-cards
