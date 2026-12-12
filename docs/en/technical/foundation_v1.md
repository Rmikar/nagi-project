---
layout: default
lang: en
status: current
last_updated: 2026-12-13
title: "Technical Foundations"
description: "Technical boundaries for supporting Nagi without centralizing authority in an AI, score, ledger, data base, or provider."
permalink: /en/technical/foundation_v1.html
source_language: ja
source_url: /technical/foundation_v1.html
translation_status: "working translation"
translation_last_reviewed: 2026-12-13
---

# 🫧 Technical Foundations
## — So that technology does not break Nagi's centerless structures

Nagi's technology is not for managing society through one screen, one ledger, or one AI.

It is a foundation that helps people and communities continue choosing their own lives, memories, and culture: helping, connecting, and explaining only when needed.

## 1. Five principles

- **Polycentricity**: Do not depend on one operator, one AI, or one data foundation.
- **Choice**: Preserve the options to use AI, consult only people, move to another AI, leave no record, or exit midway.
- **Minimal data**: Do not handle data whose purpose, necessity, and duration cannot be explained.
- **Explanation and challenge**: Attach grounds, uncertainty, alternatives, and a route for challenge to each proposal.
- **Portability**: People can inspect, export, and move their records, settings, and scope of delegation to another route.

## 2. Technical layers

| Layer | Role | What it protects |
|---|---|---|
| Personal layer | The person manages memory, settings, consent, and scope of delegation | deletion, portability, suspension |
| Community and organizational layer | Services for culture, education, care, and collaboration | local autonomy and context |
| Interoperability layer | Exchange only the minimum necessary information with a purpose and time limit | consent and purpose limitation |
| Public layer | Translation, accessibility, and shared knowledge | access for everyone |
| Audit and remedy layer | Explanation, complaints, incidents, bias, and objections | independence and review |

Every layer retains an alternative route that can be used with people alone.

## 3. Handling records

A record does not always increase trust. Records are separated by purpose.

- **Personal memory**: Managed by the individual and portable or deletable.
- **Shared records**: Purpose- and time-limited, with personal information minimized.
- **Cultural archives**: Accompanied by an intention to inherit and by context, with a chosen scope of publication.
- **Public audit records**: Retain only what is necessary for institutional accountability.

The freedom to decide what not to retain takes priority over recording everything.

### Separating proof from personal data (design note)

Protecting personal information does not require putting raw data on a shared ledger. Nagi distinguishes **storage of personal data** from **proof of the facts that need to be verified**.

- Raw data: keep it in a person's own vault, with a specialist credential issuer, or a combination of the two, with limited purpose and retention.
- Proof: provide signed evidence only of facts needed by the recipient, such as age, qualifications, residence, or contract status.
- Status: enable checking validity, revocation, and renewal without exposing reasons or life histories.
- Audit: enable review of who attested to what, and under which rules revocation occurred.

If blockchains or distributed ledgers are used, limit them to signer registration, tamper detection, proof status, and audit clues. **Do not record raw personal information, private keys, or detailed usage histories directly; a ledger does not automatically guarantee confidentiality, consent, or access control.**

Personal storage may reduce concentrated breaches but entails lost keys, device failure, inheritance, and recovery burdens. Specialist institutions may consolidate operational costs but can become centers of surveillance, exclusion, monopoly, or single points of failure. Hybrid arrangements may also create gaps in accountability.

The storage custodian is therefore not fixed. Compare designs including recovery, correction, deletion, revocation, challenge, replacement of credential issuers, removal of malicious issuers, and human-only alternatives.

## 4. Boundaries for AI and automation

AI may help translate and summarize materials, support accessibility, organize issues, offer counter-hypotheses, and draft explanations.

AI does not score people. Routine decisions and actions may be delegated within explicit purposes, scope, and accountability, but AI alone does not settle eligibility for basic life protections, restrictions of rights, sanctions, or final allocations of life-saving or scarce resources.

AI does not create long-term memory or infer emotions without consent as routine practice. Exceptional observation on a legal basis follows the strict conditions in [Freedom, Dissent, and Exit](../freedom_and_dissent.html) and is not general permission for long-term memory or continuous surveillance.

AI design follows [The Nagi AI Charter](../nagi_ai_charter.html), [Freedom, Dissent, and Exit](../freedom_and_dissent.html), [Memory, Consent, and the Right to Forget](../memory_and_consent.html), and [The Ethics of Social Systems](../ethics_of_social_infrastructure.html).

## 5. Audit and re-breathing

Technology can fail. Models can be biased. Operators are not complete.

Nagi's technology includes a route for requesting explanation, independent audit, human review, a means to halt high-impact functions, reporting of incidents and bias, and periodic data reduction.

Re-breathing is not only an update that adds functions. It is also an update that reduces unnecessary surveillance, excessive automation, and drift toward centralization.

## 6. Order of implementation

| Stage | What is built | Condition of success |
|---|---|---|
| Phase 0 | Human-only routes and optional conversational AI | the same support remains available without AI |
| Phase 1 | Personal vaults and screens for deletion, portability, and consent | people can handle their own records |
| Phase 2 | Interoperability among multiple routes | no closure within one provider |
| Phase 3 | Audit, challenge, and incident response | errors can be stopped and repaired |
| Phase 4 | Local and cultural public-AI commons | autonomy and diversity remain protected |

> Technology is not the center that completes Nagi.  
> It is a foundation that quietly steps back so people can live without taking one another's breath away.

→ [Nagi AI Charter](../nagi_ai_charter.html)  
→ [The Ethics of Social Systems](../ethics_of_social_infrastructure.html)  
→ [Japanese reference edition](../../technical/foundation_v1.html)
