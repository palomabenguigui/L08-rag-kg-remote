# Token cost: direct read vs. knowledge graphs

| method | cost per question | answer (full / partial) |
|---|---|---|
| direct read of both Excel files | 8,100 | full |
| graph queries | 19,600 | full |

Graph answer is full: it has the same 5 countries with the same numbers as the direct read.

## Break-even

- Build cost: 51,349 (kg-a) + 49,889 (kg-b) = 101,238 tokens (as reported by graphify; cost.json shows 0).
- Direct reads after n questions: 8,100 × n
- Graphs after n questions: 101,238 + 19,600 × n
- **There is no break-even.** The graph costs 11,500 tokens more per question than a direct read, on top of the build cost.

Per-question costs are the context growth measured in measure.md (rows 9 and 10), one run each.

## When would you build a graph?

I would build a graph when the source material is too large to read for each question and many questions will be asked against it. I would also build one when the questions are about how things connect across documents, and a short query can return just the relevant part. For two small spreadsheets and a question that needs every row compared, I would read the files directly.
