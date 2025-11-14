<!--
Sync Impact Report:
- Version: 0.0.0 → 1.0.0
- Initial constitution creation
- Principles defined: Test-Driven Development, SOLID Design, Code Conciseness, Testability First, Component Decomposition
- Templates status: ⚠ Templates pending review for alignment
- Ratification date: 2025-11-14
-->

# AIWeb Project Constitution

## Core Principles

### I. Test-Driven Development (NON-NEGOTIABLE)

**All code MUST follow strict TDD discipline:**
- Write tests FIRST before any implementation code
- Tests must be approved and confirmed failing before implementation begins
- Follow Red-Green-Refactor cycle without exception:
  1. **Red**: Write a failing test that defines desired behavior
  2. **Green**: Write minimal code to make the test pass
  3. **Refactor**: Improve code structure while keeping tests green
- No production code without corresponding tests
- Test coverage MUST be meaningful, not just quantitative metrics

### II. SOLID Design Principles (MANDATORY)

**Every component MUST adhere to SOLID principles:**
- **Single Responsibility**: Each class/module has ONE reason to change
- **Open/Closed**: Open for extension, closed for modification
- **Liskov Substitution**: Subtypes must be substitutable for base types
- **Interface Segregation**: No client should depend on unused interfaces
- **Dependency Inversion**: Depend on abstractions, not concretions

When violations detected, immediate refactoring required before proceeding.

### III. Code Conciseness and Clarity

**Code MUST be concise, clear, and purposeful:**
- Write the minimum code necessary to solve the problem
- Favor readability over cleverness
- Self-documenting code preferred; comments only for complex logic
- Functions should do one thing and do it well
- Avoid premature optimization; optimize when metrics demand it

### IV. Testability as First-Class Requirement

**Every component MUST be designed for testability:**
- Dependencies injected, not hard-coded
- Side effects isolated and mockable
- Pure functions preferred where applicable
- Integration points clearly defined with test doubles available
- Test setup should be simple and obvious

### V. Component Decomposition

**Complex files MUST be decomposed into focused components:**
- When a file exceeds single responsibility, split immediately
- Maximum file size: ~200-300 lines (guideline, not hard limit)
- Decomposition criteria:
  - Multiple concerns mixed in single file
  - Difficulty writing focused unit tests
  - High cyclomatic complexity
  - Multiple reasons for modification
- New components maintain SOLID principles and test coverage

## Development Workflow

**Standard development cycle:**

1. **Specification Phase**
   - Define feature requirements clearly
   - Identify component boundaries upfront
   - Plan test scenarios before coding

2. **Test Creation Phase**
   - Write comprehensive test cases
   - Verify tests fail appropriately
   - Obtain approval on test approach

3. **Implementation Phase**
   - Write minimal code to pass tests
   - Maintain TDD cycle discipline
   - Refactor continuously

4. **Review Phase**
   - Verify SOLID compliance
   - Confirm test coverage and quality
   - Check for decomposition opportunities

## Quality Gates

**Code cannot proceed without passing:**
- All tests passing (100% test success rate)
- SOLID principle adherence verified
- No single file violating SRP
- Code review approval confirming constitution compliance
- Test quality review (not just coverage metrics)

## Governance

**This constitution supersedes all coding preferences and practices.**

- **Amendment Process**: Requires documented rationale, team consensus, and migration plan
- **Compliance Verification**: Every code review MUST verify constitution adherence
- **Violation Handling**: Constitution violations block merge; must be resolved immediately
- **Version Control**: Changes increment version per semantic versioning
- **Training**: All contributors must acknowledge and understand these principles

**Complexity must always be justified against simplicity.**

**Version**: 1.0.0 | **Ratified**: 2025-11-14 | **Last Amended**: 2025-11-14
