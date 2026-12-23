[![make.fun](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5.svg)](https://make.fun/bounty/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)
[![rank](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/kampungamanah/christmas-tree-b31/rank.svg)](https://make.fun/bounty/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)
[![reward](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/kampungamanah/christmas-tree-b31/reward.svg)](https://make.fun/bounty/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)

# The Christmas Tree's Complaint

One line, spoken by the Christmas tree itself on Christmas morning, for the
make.fun bounty above. The gate allows at most 200 characters; the shipped
line uses far fewer, because paid one-liner winners are short contrast
aphorisms rather than decorated paragraphs.

## The line

> I held 43 baubles, hot lights, crooked star since Dec 1 — 6 a.m., thirsty.

- **74 characters** (gate cap: 200; benchmark target: at most 75).
- **5 concrete specifics** counted by the program: `43 baubles`,
  `hot lights`, `crooked star`, `Dec 1`, and `6 a.m.` — with `thirsty`
  carrying the unrefilled water bowl in a single final word.
- **Voice:** first-person inventory from the tree itself, tired rather than
  narrated, naming the ornaments, lights and star the brief asks about.
- **Contrast turn:** weeks of holding everything up since Dec 1 collapse
  into the last clause — it is 6 a.m. on Christmas morning and nobody has
  given it a drink.

## How it is chosen

`main.py` drafts nine candidate complaints and scores each one in-program:
specifics are counted with regular expressions over named objects, exact
times, dates and counted things; contrast and voice are each judged 0–5
with the reason written beside the number; economy rewards the short shape.
The highest total wins deterministically (ties break toward fewer
characters, then draft order), and the winner is written to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, defaulting to `/output/entry.txt`.

## Run it

```sh
python3 -P -s main.py
```

That prints the full scoring table for all nine candidates, then writes the
winning line. Re-running produces byte-identical output, so the entry a
judge reads is exactly the line quoted above.

## License

MIT — see [LICENSE](LICENSE).
