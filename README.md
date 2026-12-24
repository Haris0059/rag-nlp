# Product Assistant (Team 3)

IT 3004 Natural Language Processing, Lab 11-12. We take photos of food labels, pull out the data, check it, and build an assistant that answers questions about the products.

**Photos → extraction → checked table → SQL + vector search → routing → answer → app**

[Open the notebook in Colab](https://colab.research.google.com/github/Haris0059/rag-nlp/blob/main/Assignment11_12_Team3.ipynb)

## Start here

1. Accept the repo invite (GitHub email or notifications).
2. Open the [Issues](https://github.com/Haris0059/rag-nlp/issues) tab and find the one that tags you.
3. Get the repo and make your own branch:
   ```bash
   git clone https://github.com/Haris0059/rag-nlp.git
   cd rag-nlp
   git switch -c yourname/stage-N
   ```
4. Do your cells, then push and open a pull request:
   ```bash
   git add Assignment11_12_Team3.ipynb
   git commit -m "Add retrieval function"
   git push -u origin yourname/stage-N
   ```
   GitHub then shows a "Compare & pull request" button.

You can't push to `main`. Haris merges all pull requests.

## Who does what

| Person | Job | Cells |
|---|---|---|
| Haris | Team lead, gold questions, report, merging | 0, 10, 11 |
| Lana | Photos and extraction | 1, 2 |
| Kerim Hodžić | Clean rows, check numbers against the packages | 2, 3 |
| Fadil | Search index, chunking, retrieval | 4 (index), 5, 6 |
| Abdurrahman | SQL table, exact queries, routing | 4 (SQL), 7 |
| Mirza | `answer()` and the app | 8, 9 |
| Kerim Kurić | Inspector: gold questions with Haris, scoring, error causes | 10 |

Everyone also writes the ✍ "Our decision and why" cell for their own stage.

## What's in the repo

| File | What it is |
|---|---|
| `Assignment11_12_Team3.ipynb` | The whole project |
| `photos/` | 31 photos of 13 products (`_a` front, `_b` back, `_c`/`_d` extra) |
| `AGENTS.md`, `CLAUDE.md` | Instructions your AI assistant reads |

## Good to know

- **Don't wait for the real data.** Use the `PROTOTYPE` table in cell 3.3 until `products.csv` is ready.
- **Change only your own cells**, so pull requests don't conflict.
- **Never commit API keys.** This repo is public.
- **Need something from someone?** Open an issue and tag them.
- **Haris and Kerim Kurić:** don't read the outputs in stage 2 until `gold.csv` is saved.
