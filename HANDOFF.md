# Handoff — Seraphiel Nexus Archive search plugin

Updated: 2026-12-13. This repo is meant to be public: keep API keys, vector store ids, corpus text and Seraphiel's instructions out of it.

## What this is

A TypingMind / TypingMind Teams (TypingCloud) HTTP-action plugin. It searches an OpenAI vector store directly (`POST https://api.openai.com/v1/vector_stores/{vector_store_id}/search`) and returns the matching passages word for word to the chat model as `{"passages": [...]}`. Settings entered in TypingMind: OpenAI API key, vector store id, passages per search (default 20, range 1–50).

It replaces TypingMind's official "OpenAI File Search" plugin for Seraphiel Nexus, a reader service that must answer only from an approved source corpus or refuse.

## Why it exists

The official plugin makes a second `/v1/responses` call (keyword string in, `file_search` tool, no instructions) and its result transform `output[?type=='message']|[0].content[]` returns only that second model's written answer plus file-citation file names. The chat model never sees the source passages.

Observed 2026-12-13: on the question "what is Hawaii's significance in relation to the MCEO Freedom Teachings", TypingCloud (GPT-6 Luna + official plugin) refused for two different users, although the plugin ran. The same question through a direct Responses request with hosted `file_search` found the matching material (Kauai) at the top of 20 passages and answered. Offline replay of the official transform on that recorded data: 0 of 20 passages reach the chat model, 3 knowledge-pack file names do. This plugin on the same data: 20 of 20 passages verbatim, 0 file names.

## Design decisions

- No second model: the chat model reads the passages itself, under its own instructions.
- Transform: `{passages: data[].join(`"\n\n"`, content[?type=='text'].text)}`. File names, file ids and scores are dropped on purpose (the service's instructions forbid revealing knowledge file names). The JSON literal `` `"\n\n"` `` is required: a JMESPath raw string `'\n\n'` would join with a literal backslash-n.
- `rewrite_query: true` on the search request.
- Tool description tells the model to search once before any question about the teachings, including familiar ones (the official plugin's description told it to search only for questions "outside of the assistant's immediate knowledge").
- `outputType: respond_to_ai`.

## How TypingMind runs it (read from TypingMind's public app code, commit b736f8a, 2026-12-13)

- `{name}` variables in the body are filled with JSON escaping for strings, so quotes and line breaks in the query are safe.
- Non-2xx responses reach the model as an error string `Error: <status> <statusText>` plus the response body.
- JMES transform result is sent to the model as `JSON.stringify(result, null, 2)`; if the transform throws, the raw response text is sent.
- Import from GitHub reads `plugin.json` (and `README.md`, optional `implementation.js`) from the repo root on `main`. A subfolder path is ignored when the branch is `main`, which is why this plugin has its own repo. Importing from a private repo needs a GitHub token in the URL, which is why this repo is public.

## Tests

The offline harness lives in the private Seraphiel project, not here, because its fixtures contain corpus text: `implementation/typingmind-plugin/harness/` (`npm test`, `npm run report`). 11 of 11 checks pass against recorded data and mocks: request filling, escaping and injection, passages verbatim and in rank order, no file names or ids, empty result, error response. No live call has been made with this plugin.

## Not verified yet

- That TypingCloud imports this file and runs it as modelled (the Teams server code is not public).
- Whether TypingCloud limits plugin result size (about 57,000 characters for 20 passages).
- Whether the model calls the plugin every time (TypingMind offers tools with automatic choice) and whether it then answers instead of refusing.
- Cost of the direct vector-store search endpoint.

## Next step

The owner imports the plugin in TypingCloud from `https://github.com/VMrandy/plugin-seraphiel-archive-search`, enters the key, vector store id and 20 passages, enables it for himself only with the official plugin off, and asks the Hawaii question. Live runs are started by the owner only. Changes to Seraphiel's instructions, live settings or the corpus need the owner's yes first.
