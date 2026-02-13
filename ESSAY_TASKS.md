# ESSAY_TASKS: Tasks for api-fitness-test1

This document describes the key tasks that the **api-fitness-test1** function must perform to evaluate how well a library's API ergonomics fit a specific project context. Each task corresponds to one of the five core evaluation criteria identified in ESSAY.md, plus additional tasks for overall assessment and context interpretation.

## Task 1: Evaluate Abstraction Level Match

**Dimension**: Level of Abstraction Match

**Description**: Assess whether the library's level of abstraction is appropriately matched to the complexity of the problem described in the context. The library should neither be over-abstracted (bringing heavyweight ceremony to simple problems) nor under-abstracted (forcing manual handling of concerns that should be encapsulated).

**Key Considerations**:
- Is the problem domain described as simple/straightforward or complex/nuanced?
- Does the library's abstraction level (from low-level primitives to high-level frameworks) match the problem's inherent complexity?
- Would the library force the developer to learn and maintain conceptual overhead disproportionate to the problem's needs?
- Does the library provide the right degree of control vs. convenience for the described use case?
- Are there performance or customization requirements that would be hindered by high abstraction or made tedious by low abstraction?

**Evaluation Focus**: Determine if there is proportionality between what the problem demands and what the library's abstraction model requires. A mismatch in either direction (over or under-abstraction) should be penalized.

---

## Task 2: Evaluate Domain Concept Mapping

**Dimension**: Domain Concept Mapping

**Description**: Assess how naturally the library's core concepts, terminology, and mental model align with the domain concepts described in the context. The evaluation should determine whether a developer thinking in domain terms can express their thoughts naturally using the library's vocabulary, or whether constant translation is required.

**Key Considerations**:
- Do the library's fundamental abstractions (its nouns and verbs) correspond to domain entities and operations?
- Does the library's data model naturally express the cardinality and relationships present in the domain (one-to-many, many-to-many, hierarchical, etc.)?
- Does the library handle temporality and state in ways that match the domain's needs (event-driven, stateful, request-response, etc.)?
- Is there conceptual distance between domain concepts and library concepts, or are they naturally aligned?
- Would code written with this library read like a description of the domain, or like a translation exercise?

**Evaluation Focus**: Measure the conceptual distance between the domain model and the library's model. Natural alignment should score high; conceptual violence should score low.

---

## Task 3: Evaluate Boilerplate Cost

**Dimension**: Boilerplate Cost

**Description**: Evaluate the tax imposed by the library in terms of ceremonial code required before productive work can begin and scaffolding needed around meaningful operations. Consider both the absolute amount of boilerplate and whether it provides proportional value given the context's requirements.

**Key Considerations**:
- How much setup, configuration, and teardown code does the library typically require?
- What is the ratio of meaningful code (expressing intent) to mechanical code (satisfying library requirements)?
- Does the context indicate high-frequency operations that would be burdened by repetitive boilerplate?
- Are there team, scale, or velocity indicators suggesting that boilerplate would have compounding costs?
- Does the boilerplate buy something valuable (type safety, error handling, resource management) that the context requires, or is it pure ceremony?

**Evaluation Focus**: Assess the boilerplate cost-benefit ratio in context. Even heavy boilerplate can be justified if it provides necessary guarantees; even light boilerplate can be problematic if operations are very frequent.

---

## Task 4: Evaluate Escape Hatch Availability

**Dimension**: Escape Hatches

**Description**: Assess whether the library provides mechanisms to handle edge cases, unusual requirements, and scenarios outside the "happy path." Evaluate if the library degrades gracefully when pushed beyond its primary use cases, or if it becomes a rigid constraint.

**Key Considerations**:
- Does the library provide access to lower-level primitives when high-level abstractions are insufficient?
- Are there extension points, plugin systems, or customization mechanisms?
- Can the library's components be used independently, or is it all-or-nothing?
- Does the library interoperate with other tools and accept standard formats/protocols?
- Does the context mention unusual requirements, custom behavior, integrations, or edge cases that might need escape hatches?
- Are there performance optimization needs that might require dropping to lower abstraction levels?

**Evaluation Focus**: Determine if the library provides viable paths forward when the project inevitably encounters requirements outside the library's golden path. Lack of escape hatches is a critical liability.

---

## Task 5: Evaluate Style Compatibility

**Dimension**: Style Compatibility

**Description**: Assess whether the library's programming style, paradigm, and API idioms are compatible with the patterns and conventions described in the project context. Evaluate if code written with this library would feel like a natural part of the existing codebase or an alien enclave.

**Key Considerations**:
- Does the library's paradigm (functional, object-oriented, reactive, etc.) match the codebase's described style?
- Are the library's API patterns (declarative vs. imperative, builder vs. config objects, etc.) consistent with project conventions?
- Does the library's approach to asynchrony (callbacks, promises, async/await, blocking) match the project's patterns?
- Does the library's error handling philosophy align with the project's approach?
- Would using this library introduce stylistic inconsistency that creates cognitive context-switching?
- Are there explicit mentions of programming paradigm, existing frameworks, or team background that indicate style preferences?

**Evaluation Focus**: Measure the stylistic gap between the library and the described codebase. Style consistency reduces friction; style boundaries create cognitive overhead and error surfaces.

---

## Task 6: Assess Context Richness and Interpret Requirements

**Dimension**: Contextual Foundation

**Description**: Analyze the provided context to extract key information about the project's domain, constraints, patterns, team, scale, and lifecycle stage. This task establishes the foundation for all other evaluations by identifying what factors are most important for this specific assessment.

**Key Considerations**:
- What is the problem domain and its inherent complexity?
- What are the critical constraints (performance, compatibility, deployment environment, etc.)?
- What programming patterns, paradigms, or existing frameworks are mentioned?
- What is the team's expertise level and background?
- What scale or volume indicators are present?
- What lifecycle stage is the project in (prototype, growth, mature)?
- Are there specific requirements that would be particularly sensitive to library choice?

**Evaluation Focus**: Extract structured understanding from the unstructured context to inform the other evaluation tasks. Identify which dimensions of fitness will be most critical.

---

## Task 7: Consider Library Characteristics and Known Properties

**Dimension**: Library Profile

**Description**: Leverage knowledge of the library's API design philosophy, common patterns, ergonomic properties, and known characteristics. This task builds a profile of what using the library typically feels like based on its documented and observed properties.

**Key Considerations**:
- What is the library's fundamental design philosophy (opinionated vs. flexible, batteries-included vs. minimal, etc.)?
- What are the library's characteristic API patterns and idioms?
- What is the library's typical learning curve and cognitive overhead?
- What are commonly reported ergonomic strengths and weaknesses?
- How does the library handle the balance between simplicity and power?
- What ecosystem, language, or framework context does the library assume?

**Evaluation Focus**: Build an accurate profile of the library's ergonomic characteristics to enable meaningful comparison with the context requirements.

---

## Task 8: Synthesize Overall Fitness Assessment

**Dimension**: Holistic Integration

**Description**: Integrate findings from all evaluation criteria to produce a holistic judgment of API fitness. This is not a simple average — some dimensions may be more critical than others depending on the context, and interactions between dimensions should be considered.

**Key Considerations**:
- Which evaluation dimensions are most critical given the context's priorities?
- Are there any dealbreaker mismatches (e.g., fundamental incompatibility in abstraction level or style)?
- Are there compensating factors (e.g., poor boilerplate but excellent domain mapping)?
- Does the overall pattern suggest the library will amplify or impede developer productivity?
- Would the friction points compound or would they be manageable in isolation?
- Is this a case of "technically possible but practically painful" or "naturally aligned and ergonomic"?

**Evaluation Focus**: Produce a final fitness score that reflects not just individual criterion scores but their interaction and relative importance in the specific context. The assessment should capture whether this library is fighting against or flowing with the project's nature.

---

## Implementation Notes

Each task will be implemented as a `vector.completion` task using binary classification (LOW fitness / HIGH fitness) with the probability of HIGH serving as the scalar contribution to the final score. The tasks should be evaluated with full context and library information provided to enable nuanced, context-sensitive judgments.

The final function output will synthesize these task outputs, with Task 8 (holistic assessment) serving as the primary output while individual task scores can provide diagnostic insight into specific dimensions of fit or misfit.
