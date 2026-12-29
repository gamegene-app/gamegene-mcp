# GameGene MCP

**English** | [日本語](#japanese)

**Ask your AI how other developers made the same design call, and get their own words with a source.**

[GameGene](https://gamegene.app) records game design history: which games faced a design call, what their developers chose, why, and what they gave up, each traced to a talk, interview or postmortem. The GameGene MCP server lets Claude, ChatGPT and other MCP clients read those records while you work.

This is the public front door for the server: what it does, how to connect, and where to report problems. The server itself is hosted by GameGene; its source is not here.

## Plugin (Claude)

This is also a Claude plugin. It bundles the MCP server with **game-design-consult**, a skill that tells the AI when to reach for GameGene and how to use what comes back: it cross-checks GameGene's sourced records with general knowledge and the web, labels which parts are the developers' own words, and ends with a recommendation and cheap experiments for your game. In a project it can keep a short design log in your project (it asks before creating one).

Get it from Claude's plugin directory.

## Connect

Using it is free. In Claude, search for **GameGene** in the connector directory. In other apps, copy the server address from the **[setup page](https://gamegene.app/mcp)** and add it as a connector. The page also has instructions for each app, with screenshots.

## What you can ask

- "After I automate my factory I have nothing left to decide. What could I borrow from another genre without bringing back manual work?"
- "That example is interesting. How did another game solve the same problem?"

- "I'm designing a roguelike. What precedents are there for making losses feel fair, and what did the designers intend?"
- "Where did showing the enemy's next move come from, and why did designers adopt it?"
- "Is my idea new, or has someone already shipped it? Show me the closest games with sources."

The AI is told to answer with the source and the GameGene page of each record it uses, and to say plainly when GameGene has no record of something.

## Tools

The AI picks the tools on its own. The main ones:

| Tool | What it returns |
|---|---|
| `gamegene_discover` | Sourced examples across genres, starting with a design problem |
| `gamegene_explore` | Other solutions, contrasting judgments or uses of the same mechanic |
| `gamegene_search` | Games, Genes, creators, design moves, trivia and heuristics matching a word |
| `gamegene_game` | Everything about one game |
| `gamegene_claims` | Design moves (claims) with their evidence |
| `gamegene_joseki` | Heuristics: design judgments that recur across games, with where they came from |
| `gamegene_person` | One creator: the games they worked on and what they said |

See the [full, current list](https://gamegene.app/mcp#tools). Two tools send something to GameGene: `gamegene_request` files a research request and `gamegene_send_sources` suggests sources to check. Neither changes the records directly.

## Plans and limits

| Plan | Calls a day | Roughly | Calls a minute |
|---|---|---|---|
| Free | 200 | 10 questions | 20 |
| Supporter | 1,000 | 60 questions | 30 |

The daily limit resets at midnight Japan time. See the [current figures](https://gamegene.app/mcp#limits).

## When something is missing

If GameGene has no record of a game or a design question you need, **[send a research request on GameGene](https://gamegene.app/feedback?panel=submit)**. It goes straight into the research queue, and you are told when the result is in. Searches that find nothing are also logged and feed the daily research.

Please do not file missing records as issues here; the research request is faster.

## Issues

Use the issues here for:

- **Bugs**: a tool errors, returns something wrong, or a client cannot connect
- **Tool feedback**: a tool is hard for the AI to use, returns too much or too little, or you want a new tool or argument

## Data

- Your questions and conversations with your AI app never reach GameGene. Only the arguments of the tools the AI calls do.
- For limits, troubleshooting and service improvements, we log the tool, account, app, time and, for some tools, arguments. We delete call logs after 180 days. The content returned is not logged.
- For Discover and Explore, GameGene receives the arguments but omits them and returned record IDs from call logs. Use general design terms. Tool availability varies by app.
- Details: [how GameGene handles your data](https://gamegene.app/mcp#data), [Privacy policy](https://gamegene.app/legal/privacy)

## Related

- [game-genre-playbooks](https://github.com/gamegene-app/game-genre-playbooks) (archived): the earlier genre-by-genre playbook skill. This plugin replaces it.

---

# Japanese

[English](#gamegene-mcp) | **日本語**

**同じ設計の判断に先に当たった作り手が、何を選び何を捨てたかを、出典つきで AI から引けます。**

[GameGene](https://gamegene.app) は、ゲームの設計の系譜を記録するサイトです。どの作品がどんな判断に当たり、作り手が何を選び、なぜそうし、何を捨てたかを、講演・インタビュー・ポストモーテムの出典つきで記録しています。GameGene の MCP サーバーをつなぐと、Claude・ChatGPT などの MCP クライアントから、作業の途中でこの記録を読めます。

この repo は、サーバーの公開の入口です。できること、つなぎ方、不具合の報告先を置いています。サーバーは GameGene が運営していて、ソースはこの repo にはありません。

## プラグイン (Claude)

このリポジトリは Claude のプラグインでもあります。MCP サーバーと、スキル **game-design-consult** を一緒に入れます。スキルは、AI がいつ GameGene を引くか、引いた記録をどう使うかを決めます。GameGene の出典つきの記録・一般の知識・Web を突き合わせ、どこが作り手本人の言葉かを分けて示し、あなたのゲームへの提案と小さく試せることで締めます。プロジェクトの中では、設計の記録をリポジトリに短く残せます (作る前に訊きます)。

Claude のプラグインの一覧から入れられます。

## つなぎ方

使うのは無料です。Claude ではコネクタの «探索» で **GameGene** を検索します。ほかのアプリでは、**[つなぎ方のページ](https://gamegene.app/mcp)** にある接続先を写して、コネクタとして足します。アプリごとの画面つきの手順も、同じページにあります。

## こんなことを訊けます

- 「工場を自動化したら眺めるだけになった。手作業に戻さず、別のジャンルからヒントを探して」
- 「その例が気になる。同じ悩みを別の作品ではどう解いた？」

- «ローグライクを作っている。負けを理不尽に感じさせない作り方の先例を、作り手の狙いと一緒に挙げて»
- «敵の次の行動を見せる仕組みはどこから来た？採り入れた作品と、その狙いは»
- «この案はもう誰かが出している？近い作品を出典つきで»

AI には、使った記録の出典と GameGene のページを添えて答え、記録が無いことは «記録が無い» と分けて言うよう伝えています。

## ツール

どのツールを呼ぶかは AI が選びます。主なもの:

| ツール | 返すもの |
|---|---|
| `gamegene_discover` | 設計の悩みからジャンルを越えて探した、出典のある工夫 |
| `gamegene_explore` | 同じ悩みへの別解、定石を外した例、同じ仕組みを使った他の作品 |
| `gamegene_search` | 語に当たる作品・Gene・人物・工夫・トリビア・定石 |
| `gamegene_game` | 作品1本の全体 |
| `gamegene_claims` | 工夫 (主張) と、その根拠 |
| `gamegene_joseki` | 定石 (作品をまたいで繰り返し現れる設計の判断) と、その出所 |
| `gamegene_person` | 人物1人: 関わった作品と発言 |

いまの全部の一覧は [ツールの一覧](https://gamegene.app/mcp#tools) にあります。GameGene へ何かを送るツールは2つです。`gamegene_request` は調査の依頼を出し、`gamegene_send_sources` は確かめてほしい出典を送ります。どちらも記録を直接は書き換えません。

## プランと回数

| プラン | 1日の回数 | 質問の目安 | 1分の回数 |
|---|---|---|---|
| Free | 200 | 10問ほど | 20 |
| Supporter | 1,000 | 60問ほど | 30 |

1日の上限は日本時間の0時に戻ります。最新の数は [プランと回数のページ](https://gamegene.app/mcp#limits) にあります。

## 記録が無かったとき

欲しい作品や設計の問いの記録が無ければ、**[GameGene の調査依頼](https://gamegene.app/feedback?panel=submit)** を出してください。そのまま調査の列に入り、結果が出たら知らせます。検索で見つからなかったことも記録に残り、毎日の調査の材料になります。

記録の不足は、この repo の issue ではなく調査依頼へお願いします。そのほうが早く対応できます。

## issue

この repo の issue で受けるもの:

- **不具合**: ツールがエラーになる、誤ったものを返す、クライアントからつながらない
- **ツールへの要望**: AI が使いにくい、返す量が多すぎる・少なすぎる、新しいツールや引数が欲しい

## データの扱い

- AI アプリに送った質問や会話は、GameGene には届きません。届くのは AI が呼んだツールの引数だけです。
- 上限・不具合の調査・サービスの改善のために、呼び出しごとにツール名・呼んだ人・接続したアプリ・日時と、一部のツールでは引数を記録し、180日で消します。返した中身は記録しません。
- Discover と Explore は、引数を処理のために受け取りますが、引数と返した候補の識別子を呼び出し記録に残しません。相談は一般的な言葉に置き換えてください。使えるツールはアプリによって異なります。
- 詳しくは [データの扱いのページ](https://gamegene.app/mcp#data) と [プライバシーポリシー](https://gamegene.app/legal/privacy)

## 関連

- [game-genre-playbooks](https://github.com/gamegene-app/game-genre-playbooks) (アーカイブ済み): 以前のジャンルごとのスキル。このリポジトリのプラグインが置き換えます。
