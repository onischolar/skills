# Account, costs and limits

What the optional OniScholar account changes, what costs credits, how to pace work, and how the connection is secured. Per-command limits (page sizes, file sizes) are listed with each command in [cli.md](cli.md).

## What the account adds

Search, reading, notes, tags, citations, typesetting and import by identifier run on the user's computer against public sources, free of charge and signed out.

The OniScholar account (shared with onischolar.com: same membership and credits) is used by Desktop itself in these places:

| Desktop feature | Effect on the agent | Cost |
| --- | --- | --- |
| Reading metadata from an imported PDF (`oni import <file.pdf>`) | Desktop reads the title, authors and journal with the account, or with the user's own AI key, whichever its AI setting puts first; the other one steps in when the first cannot answer. With neither, the PDF is saved with the title printed on its first page or its file name, and the DOI printed there. A PDF imported offline is read by itself once the computer is back online. | 10 credits per PDF read; nothing is charged when the read fails. |
| Parsing a free-text reference in Desktop's add dialog | Not available from the CLI. Find the DOI and use `oni add`. | Free; needs sign-in. |
| Journal divisions and rankings (`oni papers journal`) | Rankings Desktop fetched before are answered signed out. For a journal not looked up yet, signed out, the answer is `rankings: null` with `rankingsNeedSignIn: true`; ask the user to sign in and run it again. | Free with an account. |
| Cloud sync | Managed in Desktop's settings. | By membership plan. |

When credits run out during a PDF import, Desktop notifies the user and the PDF is saved all the same. Complete its record from the DOI ([troubleshooting.md](troubleshooting.md#wrong-or-incomplete-metadata-after-a-pdf-import)), report it and carry on.

## Pacing

The local service has no rate limit and charges nothing, so pace yourself:

- Import identifiers in batches of 20–50 and check each batch's `results[]` before the next.
- Read full text one paper at a time, only for papers that pass screening.
- Page through lists with `--limit` and `--offset` instead of raising limits to the maximum.
- Each PDF import may spend credits on a signed-in account (above). Import PDFs the user asked for, not speculative ones.

## Security model

- The local service listens on loopback only, and both `oni` and the service refuse other addresses.
- The connection token lives in `agent.json`, readable only by the user, and is removed when Desktop quits. It grants full access to the local API. `oni` reads it on its own, so the token stays inside `oni`.
- `papers text` returns text, never file paths, and reads only PDFs that belong to the library.
