---
id: APP-035
title: Stream blocks as they are ready
milestone: APP-M5 · Answers you can see
labels: python, api, mobile
size: M (about 2 h)
depends_on: APP-034
---

# APP-035 · Stream blocks as they are ready

## Goal
`POST /ask/stream` sends each block as soon as it is ready, one JSON object per line, so a food
verdict appears at once and the model's blocks follow.

## Why it matters
The checked facts need no model at all, so they should not wait for one.

## You will learn
- **NDJSON**: one JSON document per line. Simpler than server-sent events when you send whole
  objects rather than tokens.
- FastAPI `StreamingResponse` with an async generator (`yield` inside `async def`, like an async
  generator function in JavaScript).
- Reading a stream on the phone: on iOS and Android, Expo's `expo/fetch` is the global `fetch`,
  and `response.body.getReader()` gives you chunks as they arrive.
- Why a chunk is not a line: a block can arrive split across two chunks.

## Steps
1. `async def stream_blocks(...)` yields the vet alert and verdict from the food list at once,
   then each block from the model.
2. `POST /ask/stream` returns `StreamingResponse(..., media_type="application/x-ndjson")`, where
   each line is `block.model_dump_json() + "\n"`.
3. API test: read the lines and check the order (vet alert, verdict, then the model's blocks).
4. In the app, `askQuestionStream(question, onBlock)` decodes chunks with `TextDecoder`, splits
   on `\n`, keeps the unfinished last piece for the next chunk, and calls `onBlock` for each
   complete line.
5. A unit test for the line splitter, including a block split across two chunks.
6. The Ask screen adds blocks as they arrive; the stagger from APP-033 now follows real arrival.
7. Keep `POST /ask` for tests and other clients.

## Acceptance criteria
- [ ] On the phone, a toxic-food verdict appears before the model has finished.
- [ ] The splitter test passes for a block split across two chunks.
- [ ] With the API stopped, the app shows the friendly error from APP-024.

## Explain it back
1. Why must the line splitter keep the leftover text between chunks?
2. When would you choose server-sent events over NDJSON?

## Notes for the AI
The gateway streams tokens with server-sent events (GW-021); this endpoint streams whole blocks.
Explain the difference. Check the Expo docs for streaming with `expo/fetch` in SDK 58 before
writing the client. Be honest about the gain: the model's blocks come from one structured-output
call, so they arrive close together; the real win is the instant food verdict, and citations later.
