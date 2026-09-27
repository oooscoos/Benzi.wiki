# FAQ

## How do I get at it — API, CLI, SDK, MCP, my own harness?
`pip install benzi` gets you both: `benzi`, the same agent as the browser and VS Code, from your own terminal, and `benzi-mcp`, the same compiled index exposed as tools over MCP for whatever agent you already run — Claude Code, Cursor, your own harness. The [VS Code extension](https://marketplace.visualstudio.com/items?itemName=varianttech.benzi) is a separate install, straight from the Marketplace (or search "Benzi" inside VS Code's own Extensions panel) — no `pip` needed for that one. An SDK and a hosted API still sit on that same index but aren't out yet.

## Does my code leave my machine?
In VS Code, the CLI, or over MCP, the compiler runs locally: your project is parsed on your machine, the index is built there, and it stays there. Nothing is uploaded, nothing is embedded into a vector store, and no copy of your repo is kept anywhere. What does leave is the same thing that leaves with any AI assistant — the specific snippets the agent actually reads while answering you go to the model as part of the prompt, straight from your machine to your own provider on the CLI and MCP, never through Benzi's servers. Reading less is the point of the index: on the 24-bug comparison Benzi opened **9,125** lines where Claude Code opened 20,704, so there is materially less of your code in flight. The browser demo is different by nature — it downloads a *public* repo to the server, works on it read-only for your session, and deletes it when the session ends.

## Do I need an API key?
For the browser demo, no — there's no key to get, no provider account to create, no config file. For the VS Code extension, MCP, and the headless CLI, yes: run `benzi_login` once to bring your own Anthropic or OpenAI-compatible key.

## Is it actually free?
Yes — Benzi itself doesn't charge, on any surface. The browser demo and VS Code extension need nothing else at all; the CLI and MCP are BYOK, so you pay your own model provider for usage, same as running any other tool with your own key. Benzi is early and actively in development — that's the trade you're making, not a paywall.

## Can I point it at a private repo?
Not on the web demo — that's public repos only, fetched over the public GitHub API with no credentials. Everywhere else (VS Code, the CLI, MCP), yes: all three analyze whatever local path you point them at, private or not, because the compiler runs locally.

## How large a repo can it handle?
VS Code handles real codebases — `microsoft/vscode` at 923k indexed lines builds in just over two minutes, then caches. The browser demo is capped at 2,000 analyzable files and skips individual files over 2 MB, so a very large repo will be refused there but works fine in the extension.

## How is this different from Cursor, Copilot, or Claude Code?
They find code by searching text — grep, or embedding similarity. Benzi resolves it first: a tree-sitter compiler builds a real index of symbols, call edges, inheritance and data flow, and the agent queries that index instead of guessing which files to read. The practical difference is in [what the index actually changes](https://github.com/oooscoos/Benzi#what-the-index-actually-changes) — the same 24 bugs, 2.3× less source read than Claude Code on the same model.

## How is this different from CodeGraph?
CodeGraph is the closest comparison there is, because it's the other tool that indexes rather than searches — but the difference is approach, not just scope. CodeGraph **retrieves**: its index is a database, queried with full-text search and ranked by a walk over the graph, and what comes back is the set of candidates most likely to be relevant. Benzi **resolves**: the compiler settles what a name actually binds to before any question is asked, so a query returns the answer rather than a ranked list to sift. Retrieval improves as its ranking improves; resolution is either correct or honestly refuses — which is why Benzi has an unresolved tier at all, and why it will tell you a call site is ambiguous instead of picking the likeliest target.

The second difference is what gets modelled. Benzi's index is not a traditional symbol map — every declaration in the repo as a node, every reference as an edge, complete and flat. It is shaped the way an engineer reads unfamiliar code: **file → scopes → call flow → data and control flow**, each level answering the question the previous one raises. That is the level the work actually happens at, which is what makes the index usable by a model rather than only by a graph browser.

Benzi also exposes its index over MCP, which is the nearer apples-to-apples comparison. We ran CodeGraph's own benchmark — their six repos, their questions, their published methodology — on Claude Sonnet 5, and had four models (Gemini, DeepSeek, Claude, ChatGPT) score every answer from a fresh chat with no shared context. All four ranked Benzi Product first. Full answers, scores and reasoning: [benzi.fly.dev/benchmark_codegraph](https://benzi.fly.dev/benchmark_codegraph).

## My language isn't Python — how much do I lose?
The structural map is built the same way in all ten languages: symbols, call edges, references, inheritance, data flow. So a Go or TypeScript project gets a real index and real navigation. Two things differ. The runtime tracer is Python-only — it executes code and records real calls and values, and nothing else has that yet. And depth varies by language: constructs particular to one language aren't all modelled yet — see [Language support](https://github.com/oooscoos/Benzi#language-support).
