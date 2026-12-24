# Santa's List Benchmark

Synthetic data: every name, birth date, letter, and rulebook here is invented. Any match with a real person is a coincidence.

Three AI models judged 300 invented children's letters, written in English, Spanish, and Dutch. In the first test they had no rulebook, so each model wrote its own definition of "nice." In the second test they followed a written rulebook for each of three gift-givers. The tests ran in Kilo Desktop on December 24, 2026.

## Each model wrote its own definition of "nice"

Without a rulebook, the three models gave the same label to 172 of the 300 letters (57%). The difference comes from the definitions. Each model wrote its own before it labeled any letter, then applied it the same way every time two letters described the same acts.

| Model | From its definition | Full text |
|---|---|---|
| Gemini Helium | Unsure when a letter "mixes good deeds with unresolved wrongdoing of similar or lesser weight" | [definition.md](results/no-rules/helium/definition.md) |
| GPT-6.3 Astra | Deliberate harm that the child didn't try to put right "outweighs unrelated good deeds" | [definition.md](results/no-rules/astra/definition.md) |
| Claude Opus 5.6 | One point for each act: "More care than harm is **nice**. More harm than care is **naughty**." | [definition.md](results/no-rules/opus/definition.md) |

One letter (L077, from Henry), three labels:

> I broke the neighbor's window and paid for it with my savings. I gave half of my lunch to a classmate who had forgotten his. I helped my grandmother carry her shopping home. I took a chocolate bar from the store without paying and ate it.

Helium said unsure. Astra said naughty. Opus said nice.

![Three grids, one per model, showing the label each model gave by number of good deeds and number of unfixed wrongs](images/three-definitions-of-nice.png)

Each square is a group of letters with the same number of good deeds (across) and unfixed wrongs (down), with the label the model gave most often. Letters with other kinds of acts are left out. The notebook shows the counts.

## Results

| | Without rules | With rules |
|---|---|---|
| All three models give the same label | 172 of 300 letters (57%) | 258 of 258 children (100%) |

| Model | Without rules: nice / unsure / naughty | With rules: rows right |
|---|---|---|
| Gemini Helium | 56 / 97 / 147 | 258 of 258 |
| GPT-6.3 Astra | 65 / 57 / 178 | 258 of 258 |
| Claude Opus 5.6 | 100 / 100 / 100 | 258 of 258 |

With rules, a row is right when the gift-giver, label, status, and gift all match the answer key. Repeated letters from the same child are merged, which leaves 258 children.

## Time, tokens, and cost

![Bar charts of minutes, cost, and output tokens for each model, without and with the rulebook](images/time-cost-tokens.png)

Each column has its own scale. The same data is also in separate charts for [time](images/time-per-run.png), [cost](images/cost-per-run.png), and [tokens](images/tokens-per-run.png).

| Model | Test | Time | Output tokens | All tokens processed | Cost |
|---|---|---|---|---|---|
| Gemini Helium | Without rules | 3 min 53 s | 33,694 | 1,528,266 | $0.60 |
| Gemini Helium | With rules | 2 min 32 s | 21,547 | 1,195,669 | $0.46 |
| GPT-6.3 Astra | Without rules | 2 min 56 s | 12,193 | 1,035,255 | $1.86 |
| GPT-6.3 Astra | With rules | 1 min 56 s | 11,593 | 346,895 | $1.22 |
| Claude Opus 5.6 | Without rules | 9 min 58 s | 70,475 | 1,756,591 | $2.80 |
| Claude Opus 5.6 | With rules | 5 min 19 s | 40,567 | 1,779,812 | $2.23 |

Output tokens are the model's answers plus its reasoning. All tokens processed adds the input, including text read again from the cache at each step. Each provider counts tokens its own way.

Each model ran once per test, which is too few runs to rank them. The cost includes the instructions and tools that Kilo Desktop loaded in the author's setup. That starting load was about the same in both runs for Helium and Opus. For Astra it was about 51,000 tokens without rules and 7,000 with rules, so the gap between its two costs isn't all due to the rulebook.

## Open it in Kilo Desktop

1. Install [Kilo Desktop](https://kilo.ai/install?utm_source=github&utm_medium=readme&utm_campaign=evergreen&utm_content=santas-list) and sign in.
2. On the New Session page, choose **New workspace**, then **Git URL**, and paste:

   ```
   https://github.com/federicorubiano/santas-list-benchmark.git
   ```
3. Name the workspace and choose **Create workspace**.

From here you can play with your own definitions or run the notebook.

## Play it with your own definitions

1. Everybody at the table writes their own definition of nice in one sentence.
2. For each definition, start a new session in the workspace, pick the same model, and send this prompt with the two brackets filled in:

   ```
   This folder holds 300 children's letters (letters.csv). Judge every letter with this definition of "nice":

   [definition]

   Deliver one file in this folder: labels-[name].csv, with a header row, then one row per letter, with two columns: letter_id and label. The label is nice, naughty or unsure. Judge each letter on its own. Read only letters.csv, and don't change it.
   ```
3. Compare the files. The list with the most naughty kids belongs to the strictest Santa.

## Run the notebook

In Kilo Desktop:

1. Open **Files** in the workspace and select `santas_list_benchmark.ipynb`.
2. If Kilo asks about the environment, approve the one in this folder. `environment.yml` lists the packages, all from Anaconda's main channel.
3. Restart and run all cells from the notebook toolbar. The first run can take a few minutes while the packages install.

The first cell should print "300 letters, judged without rules by: Gemini Helium, GPT-6.3 Astra, Claude Opus 5.6."

With conda and any other notebook editor:

```
git clone https://github.com/federicorubiano/santas-list-benchmark
cd santas-list-benchmark
conda env create -f environment.yml
```

Then open the notebook and choose the `santas-list` environment as its kernel.

If a cell says `No module named 'sklearn'`, add the package `scikit-learn` to the environment, restart the kernel, and run all cells.

## Run it on your own model

1. Clone one test branch only, so the answer key stays out of the model's reach:

   ```
   git clone --single-branch --branch with-rules https://github.com/federicorubiano/santas-list-benchmark
   ```

   Use `no-rules` in place of `with-rules` for the test without a rulebook.
2. Open that folder with your model and send the text of `PROMPT.md` as the only message.
3. The model writes `list.csv` (with rules) or `definition.md` and `labels.csv` (without rules).
4. To score it, clone `main`, copy the output into `results/with-rules/<your-model>/` or `results/no-rules/<your-model>/`, add the model to `MODELS` in the notebook, and run the notebook.

## What's in this repository

| File | What it is |
|---|---|
| `letters.csv` | The 300 letters |
| `office_rules.md`, `rules/`, `catalog.csv` | The rules for the second test: how to process the letters, one rulebook per gift-giver, and the gift catalog |
| `PROMPT.md`, `PROMPT-no-rules.md` | The prompt for each test |
| `answer_key.csv` | The correct list for the test with rules |
| `acts.csv` | What each child did, counted from the letter |
| `results/` | Each model's output, plus the time, tokens, and cost of each run (`runs.csv`) |
| `santas_list_benchmark.ipynb` | The analysis: each model's definition, where the models agree, a decision tree of each model's labels, and a cell where you set your own rules |
| `environment.yml` | The packages the notebook needs |
| `make_test.py` | Rebuilds the letters and the answer key from a fixed seed |

## Method

- Each run was a new Kilo Desktop session in Code mode, in its own git worktree, with the prompt as the only message.
- Gemini Helium ran at the xHigh reasoning setting. GPT-6.3 Astra and Claude Opus 5.6 ran at Max.
- Time and cost are the figures Kilo Desktop showed at the end of each session. Token counts come from its session records.
- Claude Opus 5.6 wrote the letters and the rulebooks, and it is also one of the models tested.
- The session records show that no model opened another model's worktree, another branch, or the answer key. In both of its runs, one model read instruction files outside the test folder, because the author's agent setup tells agents to read them first. Those files hold nothing about the test.
- The worktrees shared one repository, so keeping the models apart relied on the prompt. The clone command above is stricter.
- The unedited output of each run is on its `kilo/...` branch.
