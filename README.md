# API Fitness Test (api-fitness-test1)

## Overview

The **api-fitness-test1** function evaluates how well a library's API surface and ergonomics fit a specific project context. It returns a continuous fitness score from 0.0 (fundamentally wrong for the problem) to 1.0 (perfectly fitted for the use case).

Rather than measuring features or popularity, this function measures **friction** — the resistance encountered when translating developer intent into working code through the library's API.

## Purpose

When selecting libraries for a project, teams face a consequential decision: not just "can this library do what we need?" but "is this library *well-fitted* to our specific project environment?" Library selection impacts long-term maintainability, developer productivity, and cumulative friction costs.

This function brings rigor and consistency to that decision by evaluating:

1. **Abstraction Level Match** — Does the library's complexity match the problem's complexity?
2. **Domain Concept Mapping** — Do the library's concepts naturally express domain ideas?
3. **Boilerplate Cost** — Is the ceremony-to-value ratio justified in context?
4. **Escape Hatch Availability** — Can developers handle edge cases gracefully?
5. **Style Compatibility** — Does the library's paradigm match the codebase's patterns?

## Input

The function accepts two inputs:

- **context** (string): Rich, unstructured description of the project environment including domain, code patterns, constraints, team characteristics, scale, and lifecycle stage
- **library** (string): Name or identifier of the library to evaluate

## Output

A single scalar value from 0.0 to 1.0:

- **0.0-0.2** — Fundamental mismatches; library is wrong for the problem
- **0.2-0.4** — Significant friction; several misaligned criteria
- **0.4-0.6** — Mixed fit; workable but with notable compromises
- **0.6-0.8** — Good fit; mostly aligned with minor friction points
- **0.8-1.0** — Excellent fit; highly adapted to context

## Implementation

The function uses 8 `vector.completion` tasks:

1. **Abstraction Level Match** — Evaluates proportionality between library complexity and problem complexity
2. **Domain Concept Mapping** — Assesses conceptual alignment between domain and library models
3. **Boilerplate Cost** — Evaluates ceremony overhead and cost-benefit ratio
4. **Escape Hatch Availability** — Determines flexibility for edge cases and special requirements
5. **Style Compatibility** — Measures paradigm and idiom alignment
6. **Context Richness** — Evaluates reliability/comprehensiveness of the provided context
7. **Library Profile** — Assesses the library's general ergonomic design quality
8. **Holistic Fitness Synthesis** — Integrates all criteria into a comprehensive judgment (primary output)

Each task produces a binary assessment (LOW/HIGH) that is converted to a probability score (0.0-1.0). Task 8's HIGH probability serves as the primary function output.

## Use Cases

- **Library Selection** — Evaluate candidate libraries for new projects against project requirements
- **Migration Decisions** — Assess fitness of alternative libraries before investing in migration
- **Architecture Reviews** — Verify current library choices remain well-fitted as project requirements evolve
- **Dependency Management** — Evaluate new dependency proposals during code review
- **Automated Recommendations** — Build systems that recommend libraries ranked by fitness

## Philosophy

API fitness is a **relational property** — not an intrinsic quality of the library, but a function of how well the library is adapted to its specific project environment. The same library may be perfectly fitted for one context and fundamentally wrong for another.

The evaluation is grounded in the principle that **friction is the enemy**. Low friction means the library amplifies developer productivity; high friction means it constantly interpososes itself between thought and code.

## Examples

### Perfect Fit (0.9+)
```
Context: "Interactive web UI in TypeScript. Functional composition patterns. 
           Async/await throughout. Growth stage. Experienced team."
Library: "React"
Expected: 0.92
```

### Poor Fit (0.1-)
```
Context: "Real-time trading platform. Sub-millisecond latency. 10M+ events/sec.
           Rust systems programmers. Need low-level control."
Library: "Pandas"
Expected: 0.05
```

### Mixed Fit (0.5)
```
Context: "Web project in Java"
Library: "Spring Boot"
Expected: ~0.65 (adequate for Java web but lacks detail for precise evaluation)
```

## Technical Notes

- The function evaluates based on the model's knowledge of the library. For very new or obscure libraries, scores may have lower confidence.
- Context richness directly affects evaluation reliability. Rich contexts (with domain, patterns, team, scale details) produce more reliable assessments.
- Some libraries are composite (React vs. React hooks vs. React class components). Evaluation may be specific to which aspect is being assessed.
- No API key is required — tests run against a local evaluation server.
