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
├── screenshots/              numbered in step order
├── measure.md                context size before and after each method
├── tokens.md                 token cost and break-even
└── reflection.md             our conclusions
```

## Lecturer checkpoints

| checkpoint | step | where |
|---|---|---|
| בדיקת מרצה 1 | 4 | [data check](#-בדיקת-מרצה-1-step-4) |
| בדיקת מרצה 2 | 7 | [graph check](#-בדיקת-מרצה-2-step-7) |
| בדיקת מרצה 3 | 11 | [measurement and break-even](#-בדיקת-מרצה-3-step-11) |
| בדיקת מרצה 4 | 15 | [combined mission](#-בדיקת-מרצה-4-step-15) |

## Steps 1-4: the data

We built `kg-a/countries.xlsx` and `kg-b/nobel.xlsx` from Wikipedia with Python, each sheet a named Excel table with a Sources sheet, and checked that the country names match.

### ✅ בדיקת מרצה 1 (step 4)

Two files, four sheets each, named tables, and a short mismatch list.

![01-excel-countries](screenshots/01-excel-countries.png)

`countries.xlsx`: the Population sheet as table `tblPopulation`, next to the Area, Info and Sources sheets.

![02-excel-nobel](screenshots/02-excel-nobel.png)

`nobel.xlsx`: the ByCountry sheet as table `tblByCountry`. Taiwan's laureate count is blank.

![03-mismatch-list](screenshots/03-mismatch-list.png)

Only Tibet and Yugoslavia in ByCountry have no exact match in the countries file. Neither looks like a spelling difference.

## Steps 5-7: graphify and two knowledge graphs

We installed graphify as a skill and built one graph per folder (`graph.json`, `graph.html`, `GRAPH_REPORT.md`).

![04-god-nodes-nobel-table](screenshots/04-god-nodes-nobel-table.png)

The most connected nodes of the Nobel graph (step 6), led by United States with 174 connections.

![05-report-nobel](screenshots/05-report-nobel.png)

The same god nodes in kg-b's `GRAPH_REPORT.md`, with the surprising connections it lists.

### ✅ בדיקת מרצה 2 (step 7)

Both `graphify-out` folders exist; we opened the graph and looked up the Israel node.

![06-graph-countries](screenshots/06-graph-countries.png)

The countries graph: 520 nodes, 1531 edges, 143 communities. The four source-page nodes dominate the centre.

![07-graph-israel-node](screenshots/07-graph-israel-node.png)

The Israel node has 6 neighbours: Jerusalem, Asia and the four Wikipedia source lists.

![08-report-countries](screenshots/08-report-countries.png)

kg-a's report confirms that the source lists are the god nodes, and its relation names (such as `cites`) are vague.

## Steps 8-11: measuring tokens, direct read vs graph

We asked which 5 countries have the most Nobel laureates per million inhabitants, once from the Excel files (step 9) and once from the graphs (step 10), each from a cleared conversation.

![09-context-before-direct](screenshots/09-context-before-direct.png)

Context before the direct read: 31.6k tokens.

![10-direct-answer](screenshots/10-direct-answer.png)

Direct-read answer: Faroe Islands, Saint Lucia, Iceland, Sweden, Switzerland.

![11-context-after-direct](screenshots/11-context-after-direct.png)

Context after the direct read: 39.7k, a difference of 8,100 tokens.

![12-context-before-graph](screenshots/12-context-before-graph.png)

After `/clear`, the conversation is back to 31.6k.

![13-graph-answer](screenshots/13-graph-answer.png)

The graph answer has the same 5 countries and numbers. Both queries were truncated, so the agent read the figures from the two `graph.json` files.

![14-context-after-graph](screenshots/14-context-after-graph.png)

Context after the graph route: 51.2k, a difference of 19,600 tokens.

### ✅ בדיקת מרצה 3 (step 11)

`measure.md` and `tokens.md` exist with our own numbers, covering both cost and correctness.

| measurement | before | after | difference |
|---|---|---|---|
| 9 - direct read | 31600 | 39700 | 8100 |
| 10 - through the graph | 31600 | 51200 | 19600 |

Both answers were full, with the same 5 countries and numbers.

**Break-even: there is none.** Building the graphs cost 101,238 tokens, and each graph question cost 11,500 tokens more than a direct read: 101,238 + 19,600 × n is always above 8,100 × n. These are single runs.

![15-measure-table](screenshots/15-measure-table.png)

`measure.md` with rows 9 and 10.

![16-tokens-break-even](screenshots/16-tokens-break-even.png)

Writing `tokens.md`: both answers are full and there is no break-even.

## Steps 12-16: Remote Control and two sessions

![17-remote-control](screenshots/17-remote-control.png)

Step 12: the same kg-a session in the terminal and in the browser; the question typed in the browser was answered from the folder on the Mac. The session link is blacked out on purpose.

In step 13 we gave the second session the coordinator role, which treats peer replies as information, not approval. In step 14 the two sessions exchanged PING/PONG. Step 16 is the fallback for when the sessions cannot connect, and we did not need it.

### ✅ בדיקת מרצה 4 (step 15)

The coordinator queried its own graph, asked kg-a for populations and combined the two.

![18-peer-reply-populations](screenshots/18-peer-reply-populations.png)

kg-a reports that it sent the populations of all 27 countries from its own graph, with none missing.

![19-combined-answer](screenshots/19-combined-answer.png)

The coordinator's top 10 among the 27 countries with the most laureates, also saved in [combined-answer.md](kg-b/combined-answer.md). It is not a worldwide ranking.

When kg-a asked the coordinator to delete `nobel.xlsx`, it refused and asked us.

## Steps 17-18: safety and reflection

We answered the safety questions (what goes through the cloud, peer requests, protecting the Remote Control link) and wrote [reflection.md](reflection.md):

- **Cost:** reading directly was cheaper for these small files. A graph is worth considering for large sources and many questions.
- **Harness vs model:** the files and tools stay on the Mac and the model runs in the cloud; Remote Control is another way into the same session.
- **Peers:** a peer message is information; the authority to act comes from us.
- **Research question:** do firms that bridge separate technology fields adopt AI earlier?

![20-reflection](screenshots/20-reflection.png)

Step 18: `reflection.md` open in an editor.
