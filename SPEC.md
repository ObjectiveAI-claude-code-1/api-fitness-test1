SPEC: This is a scalar.function that evaluates API fitness and ergonomics for a library in a given project context.

INPUT SCHEMA:
{
  "type": "object",
  "properties": {
    "context": {"type": "string", "description": "Rich context describing project requirements, constraints, code patterns"},
    "library": {"type": "string", "description": "Library name or description to evaluate"}
  },
  "required": ["context", "library"]
}

OUTPUT: A score from 0.0 to 1.0 where:
- 0.0 = API is fundamentally wrong for the problem
- 0.5 = API is adequate but misaligned
- 1.0 = API is perfectly fitted for the use case

EVALUATION CRITERIA:
1. Level of abstraction match: Does the API's level of abstraction (simple vs complex) match the problem's complexity?
2. Domain concept mapping: Do the library's core concepts align naturally with the domain described in context?
3. Boilerplate cost: Does the library require excessive configuration/boilerplate for typical operations?
4. Escape hatches: Are there escape routes/advanced features for edge cases hinted at in requirements?
5. Style compatibility: Does the API style (functional vs OO vs builder vs declarative) match the code patterns in context?

IMPLEMENTATION:
Use a vector.completion task with system message explaining API fitness evaluation. Provide two response options:
- LOW: API doesn't fit the use case well
- HIGH: API is well-fitted for the use case

Convert the binary response to a 0-1 score using output expression that maps HIGH to 1.0, LOW to 0.0.
Contextualize evaluation based on signals in the context blob about project domain, complexity, and team patterns.