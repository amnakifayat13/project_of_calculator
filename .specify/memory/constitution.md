<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0
- Modified principles:
  - Modern Python with Type Hints (clarified to include return types)
  - Clean and Readable Code (added docstrings, PEP 8, line length, and no magic numbers)
- Added sections: None
- Removed sections: None
- Templates requiring updates: None
- Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Set the initial ratification date for this constitution.
-->
# calcultor-project Constitution

## Core Principles

### Test-Driven Development (TDD)
Write tests first. TDD is mandatory: Tests are written, user-approved, and failing before implementation. The Red-Green-Refactor cycle is strictly enforced.

### Modern Python with Type Hints
Use Python 3.12+ with type hints for all code. All functions must include type hints on parameters and return types.
Example: `def add(a: float, b: float) -> float:`

### Clean and Readable Code
Keep code clean and easy to read. Follow established style guides and best practices.
- All functions must include docstrings explaining what they do.
  - Example: `"""Add two numbers and return the sum."""`
- Follow PEP 8 naming conventions (lowercase_with_underscores for functions).
- Lines must be under 100 characters.
- No magic numbers; use named constants.
  - Bad: `if x > 10:`
  - Good: `if x > MAX_POWER_EXPONENT:`

### Architectural Decision Records (ADRs)
Document important architectural decisions using ADRs. This provides a historical record of choices and their rationale.

### SOLID, DRY, KISS Principles
Adhere to fundamental object-oriented programming principles: SOLID, Don't Repeat Yourself (DRY), and Keep It Simple, Stupid (KISS).

## Technical Stack

- Python 3.12+ with UV package manager
- pytest for testing
- All project files must be managed in git

## Quality Requirements

- All tests must pass before merging.
- Achieve at least 80% code coverage.
- Use dataclasses for data structures.

## Governance

All pull requests and reviews must verify compliance with this constitution. Any complexity introduced must be justified. Use this document for runtime development guidance.

**Version**: 1.1.0 | **Ratified**: TODO(RATIFICATION_DATE) | **Last Amended**: 2025-11-13
