---
id: APP-027
title: Answer blocks - the contract
milestone: APP-M5 · Answers you can see
labels: python, api
size: M (about 1.5 h)
depends_on: APP-026
---

# APP-027 · Answer blocks: the contract

## Goal
`/ask` returns a list of typed **answer blocks** instead of one string, and the app's generated
types know every block type.

## Why it matters
Blocks are how an answer becomes a verdict card, numbered steps or a myth-vs-fact card instead of
a wall of text. The API decides *what* to show; the app decides *how* it looks and moves.

## You will learn
- `Literal` types and **discriminated unions** in Pydantic. In TypeScript you would write
  `{ type: "verdict"; ... } | { type: "steps"; ... }` and narrow on `type`; this is the same idea.
- `Annotated[A | B | C, Field(discriminator="type")]`: Pydantic reads `type` first and validates
  against the right model, so error messages point at the right block.
- How the union appears in OpenAPI, and in the TypeScript types generated from it (APP-025).

## Steps
1. Create `core/src/pawcite_core/blocks.py` with one model per block. Each has a `type` field
   with a `Literal` value and `model_config = ConfigDict(extra="forbid")`:
   - `TextBlock`: `type="text"`, `text` (at most 600 characters)
   - `VerdictBlock`: `type="verdict"`, `subject`, `level: Literal["safe", "caution", "toxic"]`,
     `headline`, `why`
   - `StepsBlock`: `type="steps"`, `title`, `steps: list[str]` (2 to 8 steps)
   - `MythFactBlock`: `type="myth_fact"`, `myth`, `fact`
   - `VetAlertBlock`: `type="vet_alert"`, `message`
2. Define `AnswerBlock = Annotated[TextBlock | VerdictBlock | StepsBlock | MythFactBlock | VetAlertBlock, Field(discriminator="type")]`.
3. Change `AskResponse` to `blocks: list[AnswerBlock]` and `citations: list[Citation]`, and remove
   `answer`. For now, wrap the model's answer from APP-018 in a single `TextBlock`.
4. Tests:
   - one valid example per block type parses into the right class,
   - `{"type": "verdict", "level": "maybe", ...}` fails and the error names `level`,
   - an unknown `type` fails.
5. Open `/docs` and find the union in the response schema.
6. In `mobile/`, run `npm run gen:api`, look at the generated union type, and make the Ask screen
   show the text of `text` blocks. Proper rendering comes in APP-031.

## Acceptance criteria
- [ ] `/ask` returns `blocks` with at least one `text` block, and all checks pass.
- [ ] Tests cover one valid example per block type and two invalid ones.
- [ ] The generated TypeScript type is a union with a literal `type` on each member.

## Explain it back
1. What does the `discriminator` change compared with a plain union?
2. Why do blocks carry meaning (`level: "toxic"`) rather than styling (`color: "red"`)?

## Notes for the AI
Explain discriminated unions by comparing them with TypeScript narrowing before writing code.
Keep the size limits: they keep the model's output short on purpose. Field names and code stay in
English; the text inside blocks will be Polish (APP-028).
