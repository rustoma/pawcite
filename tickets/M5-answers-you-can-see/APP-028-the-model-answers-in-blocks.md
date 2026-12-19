---
id: APP-028
title: The model answers in blocks
milestone: APP-M5 · Answers you can see
labels: python, llm, testing
size: M (about 2 h)
depends_on: APP-027
---

# APP-028 · The model answers in blocks

## Goal
The model returns JSON that matches the block schema (structured outputs, through the gateway),
in Polish. Output that does not match falls back to a single text block instead of an error.

## Why it matters
The app can only animate what it can recognise. Structured outputs turn "a paragraph" into "a
verdict, three steps and a myth".

## You will learn
- **Structured outputs**: `response_format` with a JSON Schema that Pydantic generates for you.
- `client.chat.completions.parse(..., response_format=AnswerBlocks)` in the OpenAI SDK: it sends
  the schema and returns a validated Pydantic object.
- Strict mode accepts `anyOf` but not `oneOf`, and a Pydantic discriminated union produces
  `oneOf`. (Like zod-to-json-schema, the generated schema sometimes needs adjusting.)
- Defensive parsing: validate, retry once, then fall back.

## Steps
1. Add a wrapper model `AnswerBlocks(blocks: list[AnswerBlock])`. The top level of the schema
   must be an object, not a list.
2. Update `SYSTEM_PROMPT` in `prompts.py`:
   - always answer in plain Polish, even when the question or the sources are in English;
   - `verdict` only for "can my dog eat or have X" questions; `steps` for plans and how-tos;
     `myth_fact` for common myths; `vet_alert` for anything that could be an emergency;
   - keep blocks short; never give doses; never diagnose a specific dog.
3. Write `async def answer_in_blocks(client, question) -> list[AnswerBlock]` using `parse` with
   the `chat` alias. If validation fails, retry once; if it fails again, make a normal call and
   return its text as one `TextBlock`.
4. Write `ensure_vet_alert_first(blocks)`, which moves any `vet_alert` block to the front. This is
   the safety rule in code, not only in the prompt.
5. Log which path each answer took (`blocks`, `retry` or `fallback`). The evals will use it later.
6. Tests with a fake client: valid JSON gives blocks; invalid JSON twice gives the fallback text
   block; a `vet_alert` returned last ends up first.
7. Try five real questions through the gateway (a food, a training plan, a myth, a general
   question, an emergency) and paste the JSON into the pull request.

## Acceptance criteria
- [ ] Real questions return a sensible mix of blocks, written in Polish.
- [ ] Tests cover the happy path, the fallback and the vet-alert-first rule, with no network.
- [ ] "Mój pies zjadł czekoladę" returns a `vet_alert` as the first block.

## Explain it back
1. Why does the schema's top level have to be an object?
2. The vet-alert rule is in the prompt and in code. Why both?

## Notes for the AI
Check the current OpenAI Python SDK docs for `client.chat.completions.parse` before writing code.
If the API rejects `oneOf`, convert it to `anyOf` in the schema sent to the model; Pydantic still
validates the result. If it rejects a keyword such as `maxLength`, keep the limit in Pydantic and
leave it out of the schema sent to the model. The gateway passes `response_format` through
unchanged (GW-016); check that the provider behind `chat` supports JSON Schema output. If it does
not, the fallback path must still work.
