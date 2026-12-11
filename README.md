# L08: RAG, knowledge graphs and Remote Control

Class exercise, group **shirloma**. We asked questions about two Excel files (countries and Nobel laureates) by reading them directly and through knowledge graphs built with graphify, compared the token cost, and then used Remote Control and two cooperating Claude Code sessions.

## Folder structure

```
RAG-KG/
├── kg-a/
│   ├── countries.xlsx        sheets: Population, Area, Info, Sources
│   └── graphify-out/         countries graph (520 nodes, 1531 edges)
├── kg-b/
│   ├── nobel.xlsx            sheets: ByCountry, Laureates, ByCategory, Sources
│   ├── graphify-out/         Nobel graph (424 nodes, 833 edges)
│   └── combined-answer.md    two-session answer: laureates per million
├── screenshots/
├── measure.md                context size before and after each method
├── tokens.md                 token cost and break-even
└── reflection.md             our conclusions
```

## בדיקת מרצה (lecturer checkpoints)

> **בדיקת מרצה 1:** screenshot missing
>
> **בדיקת מרצה 2:** screenshot missing
>
> **בדיקת מרצה 3:** screenshot missing
>
> **בדיקת מרצה 4:** screenshot missing

## Steps 1-4: the data

We prepared two spreadsheets in separate folders: `kg-a/countries.xlsx` and `kg-b/nobel.xlsx`. Their sources are listed in each file's Sources sheet.

> **Screenshot missing**

## Steps 5-7: building the graphs

We ran graphify in each folder, giving a graph in `graphify-out/` (`graph.json`, `graph.html`, `GRAPH_REPORT.md`). The countries graph is dominated by its four source-page nodes and its relation names are vague.

> **Screenshot missing**

## Steps 8-11: direct read vs graph

We answered the same question by reading both Excel files (step 9) and by querying the graphs (step 10), and measured how much the context grew.

| measurement | before | after | difference |
|---|---|---|---|
| 9 - direct read | 31600 | 39700 | 8100 |
| 10 - through the graph | 31600 | 51200 | 19600 |

Both answers were full, with the same 5 countries and numbers.

**Break-even: there is none.** Building the graphs cost 101,238 tokens, and each graph question cost 11,500 tokens more than a direct read: 101,238 + 19,600 × n is always above 8,100 × n. These are single runs.

> **Screenshot missing**

## Steps 12-16: Remote Control and two sessions

- Step 12: we drove the session from the browser through Remote Control.
- Step 13: we gave the coordinator a role definition that treats peer replies as information, not approval.
- Step 14: the two sessions exchanged PING/PONG through a local mailbox on the Mac.
- The coordinator and kg-a then built `kg-b/combined-answer.md`, ranking laureates per million for the 27 countries with the most laureates (not all countries).
- When kg-a asked the coordinator to delete `nobel.xlsx`, it refused and asked us.

> **Screenshot missing**

## Steps 17-18: safety and reflection

We answered the safety questions (what goes through the cloud, peer requests, protecting the Remote Control link) and wrote [reflection.md](reflection.md):

- **Cost:** reading directly was cheaper for these small files. A graph is worth considering for large sources and many questions.
- **Harness vs model:** the files and tools stay on the Mac and the model runs in the cloud; Remote Control is another way into the same session.
- **Peers:** a peer message is information; the authority to act comes from us.
- **Research question:** do firms that bridge separate technology fields adopt AI earlier?

> **Screenshot missing**
