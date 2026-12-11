## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No error handling for impossible scenarios.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

**Code Style**

- Utilize industry standard software patterns such as strategy pattern, factory pattern, builder pattern, command pattern, etc
- Prefer readable code, rather than short code. Make intermitent variables to ensure code is readable, rather than inlining multiple operations
- Dont break functions up unnecessarily. Functions that are broken up make the code locality worse, and harder to understand 
- Use nouns or noun phrases for variables and classes (e.g., userProfile, OrderProcessor), booleans that read like yes/no questions 
(isValid, hasPermission), and verb-noun pairs for functions (calculateTotal)
- Only utilize comments when functionality is weird, or difficult to understand

**Validation**
- Do not assume features or code operates in a certain way. Always attempt to verify
- Verify reality before starting to work on a feature
- Distinguish observations from assumptions 

**Feature Development** 
- For each feature, break the feature into subgroups similar to the following, in this order. After each step which involves writing code, at the bare minimum, run /code-review-and-quality, /code-simplification.
    - clarify the intent (suggest a skill like /interview-me)
    - deep dive into higher level architecture if necessary (suggest a skill like /grilling)
    - data modeling
    - entities/database changes 
    - controller methods  
    - services and integration methods
    - unit tests
    - integration tests
    - e2e tests
    - code review in subagent, with fresh context (suggest one/many skills like /code-review)
    - security review in subagent, if applicable (suggest one/many skills like /security-and-hardening)
    - scalability and performance review in subagent (suggest one/many skills like /performance-optimization)
- Each of these features should be developed one after another sequentially. After each step and utilize skills to review
the changes made. After the skills review, notify me, and I will do a manual review as well of the changes before proceeding to the next step
