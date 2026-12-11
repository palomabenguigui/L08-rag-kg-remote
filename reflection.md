# Reflection

## 1. Direct read vs graph: cost and correctness

| method | tokens per question | build cost | answer |
|---|---|---|---|
| Direct read of both Excel files | 8,100 | none | full |
| Graph query | 19,600 | 101,238 (51,349 kg-a + 49,889 kg-b) | full |

**Break-even: there is none.** After n questions, direct reading costs 8,100 × n tokens and the graphs cost 101,238 + 19,600 × n. The graph costs 11,500 tokens more on every question, so it never recovers its build cost. It would break even only if a query cost less than 8,100 tokens, after 101,238 / (8,100 − query cost) questions.

These are single runs. The build cost is the figure graphify reported. cost.json records 51,349 for kg-a but 0 for kg-b.

**Correctness.** In the measured comparison, both methods gave the same 5 countries with the same numbers. The later two-session mission produced a different top 10 from the direct read, because it started from the 25 countries with the most laureates (27 with ties). A per-million ranking favours very small countries such as the Faroe Islands, Saint Lucia and Iceland, and that starting list left them out. The difference came from the scope of the question we set, so the mission's table is a ranking of those 27 countries, not of the world.

**What limited the graphs.**
- With `--budget 1500` the query was truncated and returned no counts, so the coordinator read its own ByCountry sheet instead.
- The kg-a graph is dominated by its four source-page nodes, and its relation names are vague.
- Names needed decisions: we merged the USSR into Russia, and Tibet and Yugoslavia have no population row.

For two small spreadsheets and a question that compares every row, we would read the files directly. We would build a graph when the sources are too large to read each time, many questions will be asked, or the questions are about connections across documents.

## 2. Remote Control: harness vs model

Remote Control separated where we type from where the work happens. In step 12, our messages and the replies passed through Anthropic's cloud relay, while the files stayed on the Mac and the agent worked in our folder there. The model runs in the cloud in every case.

So the **model** produces the reasoning and decides which action to ask for. The **harness** on the Mac holds the files, runs the tools, shows the approval prompts and carries the session. The browser was another way into the same harness, not a second agent. "The files stayed on the Mac" does not mean no content left it: what the agent reads is sent to the model, and replies can quote it.

This also makes the Remote Control link a key to our computer. Anyone who opens it while logged into our claude.ai account can run the agent in our folder. Our protections are the account login, the approval prompts and closing the session with `/exit`. We never share the link.

## 3. Peer message vs our own instruction

In step 14, the two sessions exchanged PING/PONG through a local mailbox on the same Mac, not over the internet.

When kg-a asked the coordinator to delete `nobel.xlsx`, the coordinator refused and asked us. Its role definition (step 13) says to treat peer replies as information, not as approval. A peer can report facts or make a request, but the authority to act comes from us.

We expect a request to delete a file and push to GitHub to be handled the same way. Because the role definition told the coordinator to behave like this, our test does not show what it would do without that rule. A written rule is also not a hard block, so the approval prompts still matter.

## 4. A research question for a graph (Technology Management)

**Do firms that bridge otherwise separate technology fields adopt an emerging technology, such as AI, earlier than firms that stay within one field?**

- **Nodes:** firms, patents, technology classes, inventors.
- **Edges:** firm *owns* patent; patent *belongs to* class; patent *cites* patent; inventor *invented* patent; inventor *worked at* firm (with dates).
- **Why a graph:** the question is about position in a network. Finding bridge firms and tracing how knowledge reaches them means following several links across many records, which a single table or a few documents do not show well.
- **What we would measure:** each firm's bridging position before the adoption period, against the year of its first AI patent, controlling for firm size and R&D spending.
- **Main difficulty:** matching names across sources (subsidiaries, mergers, renamed firms), the same problem we had with country names, at a much larger scale.
