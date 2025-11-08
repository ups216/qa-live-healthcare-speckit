<!--
Sync Impact Report:
Version change: INITIAL → 1.0.0
Added principles:
- I. Code Quality Discipline
- II. Testing Standards 
- III. User Experience Consistency
- IV. Performance Requirements
Added sections:
- Healthcare Compliance
- Quality Assurance
Templates requiring updates:
✅ plan-template.md (constitution check section aligns with principle-driven gates)
✅ spec-template.md (success criteria requirements align with UX and performance principles)
✅ tasks-template.md (testing phase requirements align with testing standards)
⚠ checklist-template.md (may need healthcare-specific checklists)
Follow-up TODOs: None - all placeholders filled
-->

# QA Live Healthcare Constitution

## Core Principles

### I. Code Quality Discipline
All code MUST meet defined quality standards before integration. Code quality is 
non-negotiable in healthcare systems where bugs can impact patient safety. Every 
module MUST pass static analysis, maintain >80% code coverage, follow established 
design patterns, and include comprehensive documentation. Rationale: Healthcare 
software demands the highest quality standards due to regulatory requirements 
and patient safety implications.

### II. Testing Standards
Test-driven development MUST be followed for all features. Tests MUST be written 
before implementation and verified to fail. All user stories MUST have contract 
tests, integration tests covering critical paths, and unit tests for business 
logic. Automated testing gates MUST prevent untested code from reaching production. 
Rationale: Healthcare applications require extensive testing to ensure reliability 
and compliance with medical device regulations.

### III. User Experience Consistency  
All user interfaces MUST follow consistent design patterns and accessibility 
standards. Healthcare professionals rely on intuitive, predictable interfaces 
during critical moments. UI components MUST be reusable, responsive, and comply 
with WCAG 2.1 AA standards. Every interaction pattern MUST be documented and 
validated through usability testing. Rationale: Consistent UX reduces cognitive 
load for healthcare workers and minimizes errors during patient care.

### IV. Performance Requirements
All features MUST meet defined performance criteria before deployment. Response 
times MUST be <200ms for critical operations, <1s for standard operations. 
System MUST support 1000+ concurrent users with <5% performance degradation. 
Database queries MUST be optimized and monitoring MUST alert on performance 
regressions. Rationale: Healthcare systems must respond quickly during 
emergencies and handle high loads during peak usage periods.

## Healthcare Compliance

All development MUST comply with healthcare regulations and standards. HIPAA 
compliance is mandatory for all patient data handling. Features handling 
sensitive data MUST implement proper encryption, audit logging, and access 
controls. Security reviews MUST be conducted for all new features touching 
patient information. Data retention and deletion policies MUST be implemented 
according to regulatory requirements.

## Quality Assurance

Quality gates MUST be enforced at every stage of development. All pull requests 
MUST pass automated checks, security scans, and peer review. Performance testing 
MUST be conducted for features affecting system load. User acceptance testing 
MUST be completed for all user-facing features. Production deployments MUST 
include rollback procedures and monitoring alerts.

## Governance

This constitution supersedes all other development practices and is binding for 
all team members. All pull requests and code reviews MUST verify compliance with 
these principles. Any complexity or deviation MUST be explicitly justified and 
documented. Amendments require team consensus, documentation of impact, and 
migration plan for existing code. The agent guidance file MUST be consulted 
for runtime development guidance and kept current with active technologies.

**Version**: 1.0.0 | **Ratified**: 2025-11-08 | **Last Amended**: 2025-11-08
