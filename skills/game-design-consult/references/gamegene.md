# Using GameGene

Tool names may carry a server prefix; match on the suffix. If the client lists them without loading them yet, load them all in one tool search. If no GameGene tool exists, say in one line that the GameGene MCP server is not connected (connection steps are on the GameGene site) and go on with general knowledge and the web.

## Record types

- **claims (工夫)** — one game's decision: what the makers did, why, what they rejected, where it came from.
- **genes** — a mechanic traced across games.
- **joseki (定石)** — a recurring judgement with its cases. Case `relation`: `names` (maker named it), `same_judgment` (GameGene's reading — say so), `departure` (deliberately broke it).
- **struggles** — recorded design problems, each with answers from several games. Best hit when the user describes a symptom.
- **reception** (on claims) — how players received the decision (landed / split / unintended). `assessmentJa` is GameGene's reading; voices don't indicate how many felt so.

## Calls

1. `gamegene_search` with a design word (Japanese works best) and a short, generic `intent`. Narrow with `types`.
2. `gamegene_struggles` for a symptom; if nothing matches, search the underlying design word and joseki.
3. `gamegene_claims` in **one** call, `format: "cite"`. Cases in a struggle or joseki record already carry their text, one source and a page link when a `source` field is present: cite those as they are, and call this only for games or genes you have not read yet. If the answer was cut, `cut` names what is still unread; page with `offset` or ask again for just those.
4. `gamegene_joseki` with a `slug` for the full record and departures; without one, the light list of all joseki.
5. `gamegene_genes` with `compact: true` only when you need the whole mechanic map.

## Citation rules

- Makers' own words **only** when the source's `voice` is maker (if there is no `voice` field: the source type is interview or talk **and** its directness is direct). `unconfirmed`: credit the named source or author, and call it the makers' words only if that author made the game. Otherwise GameGene's reading.
- Draft/researching, or `opposingSources > 0`: say unconfirmed / disputed. `ai_generated` alone is not a warning.
- The source's author is who wrote the source, not necessarily the person in the claim.
- GameGene pages have English versions: put the path segment `en` first in the page path.
