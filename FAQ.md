# FAQ

## How do I get at it — API, CLI, SDK, MCP, my own harness?
`pip install benzi` gives you `benzi` (the CLI agent) and `benzi-mcp` (the same index over MCP, for Claude Code, Cursor, your own harness). The [VS Code extension](https://marketplace.visualstudio.com/items?itemName=varianttech.benzi) is a separate Marketplace install. SDK and hosted API aren't out yet.

## Does my code leave my machine?
No. In VS Code, the CLI, or MCP, the compiler and index run locally — nothing uploaded, no copy kept. Only the snippets the agent actually reads go to your model provider, same as any AI assistant, and less of them: **9,125** lines read vs Claude Code's 20,704 on the same 24 bugs. The browser demo differs — it fetches a *public* repo server-side, read-only, deletes it after your session.

## Do I need an API key?
No, for the browser demo. Yes for VS Code, MCP, and the CLI — run `benzi_login` once with your own key.

## Is it actually free?
Yes, Benzi doesn't charge. The CLI and MCP are BYOK, so you pay your own model provider. Early and in development — that's the trade, not a paywall.

## Can I point it at a private repo?
Not the web demo (public GitHub API only). Everywhere else, yes — the compiler runs locally on whatever path you give it.

## How large a repo can it handle?
VS Code handles real codebases — `microsoft/vscode`, 923k lines, indexes in ~2 minutes, then caches. The browser demo caps at 2,000 files, 2 MB each.

## How is this different from Cursor, Copilot, or Claude Code?
They search — grep or embeddings. Benzi resolves first: a real index of symbols, calls, inheritance, data flow, queried instead of guessed. Same 24 bugs, 2.3× less source read than Claude Code. Details: [what the index actually changes](https://github.com/oooscoos/Benzi#what-the-index-actually-changes).

## How is this different from CodeGraph?
Both index instead of search, but CodeGraph **retrieves** — ranked candidates from a queried database. Benzi **resolves** — settles what a name binds to before answering, and refuses rather than guesses when a call site is ambiguous. It also models code the way an engineer reads it — file → scopes → call flow → data/control flow — not a flat symbol graph.

On CodeGraph's own benchmark (their repos, their questions, their methodology), four models blind-judged Benzi's MCP answers first. Full results: [varianttech.net/benchmark_codegraph](https://varianttech.net/benchmark_codegraph).

## My language isn't Python — how much do I lose?
The structural index — symbols, calls, references, inheritance, data flow — is the same across all ten languages. Only the runtime tracer is Python-only, and depth varies by language — see [Language support](https://github.com/oooscoos/Benzi#language-support).
