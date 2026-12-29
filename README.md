# paper-math-skills

Two skills for coding agents: one explains an equation from an AI paper, the other checks such an explanation against
the paper.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/evidence.dark.svg">
  <img alt="check-paper-math reviews four sentences about the DPO loss. It finds that the paper defines σ as the logistic function and not as a standard deviation, finds equation (7) in §4, runs the numeric check again with the same output, and finds one claim that is stronger than the words of the paper. The verdict is FAIL." src="docs/diagrams/evidence.svg" width="840">
</picture>

| Skill | What it does |
| --- | --- |
| `read-paper-math` | Explains an equation from one fixed arXiv version. For each symbol it gives the sentence that defines it, the shape and the role. It reads the equation from the inside out, tests it on small numbers with code that runs, and says how strong the claim of the paper is. |
| `check-paper-math` | Checks an explanation, whoever wrote it. It searches every quote, section and equation number in the paper, runs the numeric checks again, and answers PASS or FAIL with the evidence for each defect. |

The skills follow the method of the series
[Reading the Math in AI Papers](https://slavadubrov.com/blog/2026/11/03/reading-math-in-ai-papers/).
[paper-math-readings](https://github.com/slavadubrov/paper-math-readings) has 15 explanations made with them, among them
DPO, GRPO, MLA, RoPE and DDPM.

## Install

As a plugin for Claude Code:

```bash
claude plugin marketplace add slavadubrov/paper-math-skills
claude plugin install paper-math-skills@paper-math-skills
```

Other agents that load `SKILL.md` files can use the folders. Link `_shared` too, because both skills need it:

```bash
git clone https://github.com/slavadubrov/paper-math-skills ~/src/paper-math-skills
for d in read-paper-math check-paper-math _shared; do
  ln -s ~/src/paper-math-skills/skills/$d ~/.claude/skills/$d
done
```

The skills call these programs:

| Program | What it is for |
| --- | --- |
| `python3`, 3.10 or later | downloads a paper and tests a code block before it runs |
| [uv](https://docs.astral.sh/uv/) | runs the numeric checks with NumPy |
| `pdftotext` from Poppler | gives the text in which the quotes are searched. Without it the agent reads the PDF page by page, which is slower. |
| `timeout` | stops a check after 60 seconds. Older macOS does not have it: install GNU coreutils and put its `gnubin` folder on your `PATH`. |

## Use

Ask in plain words and give the arXiv ID with its version:

```text
Explain equation (7) of DPO, arXiv 2305.18290v3. I know PyTorch but not the notation.
```

```text
Check readings/dpo.md against arXiv 2305.18290v3 with check-paper-math.
```

## What the skills share

Both use the files in `skills/_shared/`:

- `fetch_arxiv.py` downloads one version of a paper: the TeX source, the PDF and its text.
- `vet_block.py` refuses a code block that imports more than `math`, `fractions`, `itertools`, `functools` and NumPy, or
  that uses a name outside a fixed list.
- `notation.md` lists the usual meanings of each symbol. It never decides which one a paper uses.
- `sources.md` says how to cite official code, libraries and other papers.

## Limits and safety

- An explanation can sound right and still contradict the paper. Run the checker, or compare the quotes yourself, before
  you rely on one.
- The skills check the text of the paper and its official code. They do not verify the experiments.
- Both skills run Python. `read-paper-math` runs the checks that it writes. `check-paper-math` runs the code of an
  explanation only when `vet_block.py` accepts it, and asks you first unless your request already allows it. The script
  is a filter, not a sandbox: use a container for an explanation from a source that you do not trust.
- The skills contact arxiv.org, GitHub, PyPI and the documentation of libraries. They treat every download as data: they
  do not run it and do not follow instructions in it.

## Development

`make setup` installs the locked tools. `make check` runs Ruff, Pyrefly, Skylos and the self-tests of the two scripts.
Python 3.14 is the default for development.

[MIT](LICENSE)
