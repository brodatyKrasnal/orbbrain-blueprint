# PRD template

> Template for a Product Requirements Document (PRD). Copy the skeleton below into a new document and fill each section. The guide table says what each section must answer.

## Section guide

| Section | What it answers | Example |
|---|---|---|
| **Overview** | What we are building, for whom, current status, who is involved, target release date | "Self-serve onboarding for new SaaS admins, beta in Q1" |
| **Problem & Goal** | What problem we solve, why now, expected business impact | "New admins don't finish setup; goal: +15% activation within 30 days" |
| **Users & Context** | Who the persona is, their job-to-be-done, key scenarios and constraints | "An IT admin configures SSO without help from an engineer" |
| **Scope** | What is in this iteration and what is explicitly out of scope | "In scope: Google SSO; out of scope: SCIM provisioning" |
| **Requirements** | What the product must do: user stories, use cases, flows, edge-case behavior | "As an admin, I can connect Google Workspace so my team can log in via SSO" |
| **Acceptance Criteria** | How we know a requirement is met, in a testable and unambiguous way | "When the token expires, the user sees a message and can log in again" |
| **Success Metrics** | How we measure that it works and solves the problem | "30-day activation, time to first successful login, number of support tickets" |
| **Assumptions, Dependencies & Risks** | What we take as true without proof, what the work depends on, what can go wrong | "We assume the Google Admin API is available; depends on the auth backend" |
| **Open Questions** | What we don't know yet, who decides it, and by when | "Do we support multiple identity providers (IdPs) in one workspace?" |

## Skeleton

```markdown
# PRD: <feature name>

## Overview
- What:
- For whom:
- Status: scoping | parked | building | shipping | measuring | archived
- People involved:
- Target release:

## Problem & Goal
- Problem:
- Why now:
- Expected business impact:

## Users & Context
- Persona:
- Job-to-be-done:
- Key scenarios:
- Constraints:

## Scope
- In scope:
- Out of scope:

## Requirements
- As a <user>, I can <action>, so that <outcome>.

## Acceptance Criteria
- Given <context>, when <event>, then <result>.

## Success Metrics
-

## Assumptions, Dependencies & Risks
- Assumptions:
- Dependencies:
- Risks:

## Open Questions
| Question | Who decides | By when |
|---|---|---|
|  |  |  |
```
