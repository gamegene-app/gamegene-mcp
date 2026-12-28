# Design log (repo-local memory)

Lets each consultation build on the last. It lives in the user's project, in their language, readable by humans. Use it only inside a project; skip it silently otherwise.

A folder named design-consult under the project's docs folder (or beside an existing design folder; reuse one if found). Every file in it is Markdown:

- **game-profile** — what the game is now
- **decisions** — one row per decision, with status
- **sources** — evidence already gathered
- **history** — condensed older consults
- **consults/** — one file per consult, named by date and topic (YYYY-MM-DD-topic)

## At the start

Read game-profile, decisions and history; search consults and sources for the topic and read only the matches. Reuse evidence, name conflicts with adopted decisions, and ask in one line how `proposed`/`testing` ones went — those outcomes are evidence no database has.

## At the end

If the design-consult folder (or an existing design folder) is already there, update it without asking and say what you wrote in one line. If there is none, ask once before creating it: say it keeps the game's profile, decisions and sources in their project so the next consult builds on this one, and that nothing in it is sent anywhere. Create it only after a yes; after a no, skip it for the rest of the conversation.

**consults (one file per consult)** — the question, mode, related past consults, 結論, 根拠 (one line per precedent with label and link), 次に試すこと (each with the result that would change the decision), 残った穴. Only what a future consult needs.

**decisions** — append; never rewrite past rows except status and outcome. A table with these columns, in this order: 日付, 判断, 状態, 結果・メモ, 相談.

Status: `proposed` → `adopted` / `rejected` / `testing`. Change it only when the user decides or reports a result (if implemented in the same session, `testing`, with any measured before → after). Record outcomes with dates; if the user's words are ambiguous, say how you read them.

**sources** — sources you actually read, so they aren't searched again. A table with these columns, in this order: 出典のリンク, 作品・話題, 1行メモ, ラベル, GameGeneへ送信.

**game-profile** — create in the first consult, refine as constraints appear; mark inferences (推測). A list with these items:

- ジャンル・形式:
- 規模（人数・期間・プレイ時間）:
- 狙う体験（ピラー）:
- 制約・やらないこと（推奨や実験がこれに反したら外す。退けた案の理由もここに足す）:
- 参考にしている作品:

## Keep it small

Condense without asking when a limit is exceeded (version control keeps the old text), and say what you condensed.

| File | Limit | Condense by |
|---|---|---|
| consults | > 8 files | fold all but the 5 newest into history |
| decisions | > 25 rows | move rejected and superseded rows to history |
| sources | > 40 rows | drop duplicates and unused rows; keep rows marked sent |
| game-profile | > ~30 lines | rewrite to the current truth |
| history | > ~80 lines | merge by topic; keep decision, outcome, reason |

History is organized by topic, one line per decision: what, status and date, outcome, why.

## Privacy

The log holds unreleased details. Never copy it into searches, `intent` fields, or anything sent outside.
