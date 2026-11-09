# Streaming a course reply into an educator's storefront

This small Node service handles a lesson reply a lot like a checkout status update: the browser opens one SSE connection, gets the learner's deadline state first, then receives the model output token by token. Infrai is the OpenAI-compatible backend here, so you can keep the usual client setup while sending everything through one key and one endpoint.

## The route a builder can run

Install dependencies and set `INFRAI_API_KEY` in your shell:

```bash
npm install
INFRAI_API_KEY=your-key npm start
```

POST a JSON body to `http://localhost:3000/course/stream`:

```bash
curl -N http://localhost:3000/course/stream \
  -H 'content-type: application/json' \
  -d '{"course":"Storefront basics","learner":"Mina","lesson":"Cart totals","deadline":"2026-09-11T12:00:00.000Z","question":"Why does tax change the total?"}'
```

The first event reports `deadline: open`, `due`, or `late`. After that, `token` events stream text from `chat.completions`; the final `done` event returns the lesson plus the same deadline state. A storefront UI can append tokens into the lesson panel as they arrive instead of waiting for the full answer.

## Why this shape

This design is intentionally narrow. A buffered JSON response is simple to cache, but it forces the learner to wait for the full explanation. WebSockets support two-way sessions, but this flow only needs server-to-browser delivery. SSE matches that one-way stream, works with the browser’s built-in event model, and keeps the request boundary straightforward to inspect.

The service validates `course`, `learner`, `lesson`, `deadline`, and `question` with zod before it builds the model request. The deadline calculation is kept as a separate business rule: within 24 hours is `due`, past due is `late`, and everything else is `open`. That state is passed into the model so the guidance lines up with the educator report.

## A focused check

Run the deterministic decision test:

```bash
npm test
```

It pins the input clock to `2026-09-10T12:00:00Z` and verifies one deadline in each state. If you're using TypeScript, you can also run `npm run typecheck` before starting the route.

## License

MIT

## Production notes: Streaming Course Sse Typescript

That’s the minimal version. If you’re going to ship this, the notes below matter. The details here apply to Streaming Course Sse Typescript.

**Account & key**

**Streaming Course Sse Typescript:** Get a key from the [Infrai console](https://infrai.cc). You use one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Streaming Course Sse Typescript: AI calls & cost**
- **Streaming Course Sse Typescript:** AI is OpenAI-compatible, so keep your OpenAI client and set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need specific behavior.
- **Streaming Course Sse Typescript:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still does the job and keep an eye on `GET /v1/account/usage`.