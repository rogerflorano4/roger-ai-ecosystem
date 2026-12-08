# ADR-0001: Free-First MVP and Incremental Architecture

- **Status:** Proposed
- **Date:** 2026-12-08
- **Decision owner:** ROGER product owner

## Context
ROGER should become a working application while keeping initial costs low. The primary user is a beginner learning full-stack development and wants to use existing Google services and GitHub where practical.

## Proposed decision
Use a free-first, incremental MVP. Start with one application and a small set of separated modules. Evaluate Google-based hosting and persistence against alternatives before implementation. Do not create paid resources or use paid APIs without explicit approval.

## Options to evaluate
1. Google Apps Script with Google services: potentially low-friction for a Google-centric prototype; assess quotas, deployment permissions, security and portability.
2. React/Node/PostgreSQL: aligns with the learning roadmap and is portable; verify free hosting/database availability and operational complexity.
3. Other hosted platforms: assess current free-tier limits, data handling and vendor lock-in.

## Consequences
Positive: cost exposure is controlled; first increment remains understandable; decisions can be revisited.

Trade-offs: free tiers have changing quotas and terms; prototype choices may create migration work; manual AI workflows do not provide full automated multi-model orchestration.

## Security and operations
Keep secrets out of Git. Verify access controls before storing private data. Document backup/export and recovery. Check current official pricing and quotas before deployment.

## Review triggers
Revisit after MVP requirements are approved, hosting/persistence comparison is complete, free-tier limits become restrictive, or sensitive/multi-user data is introduced.
