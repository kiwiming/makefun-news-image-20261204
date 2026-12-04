# World news in one image — Friday 4 December 2026

Entry for make.fun competition `news-image-20261204`.

## The image

`entry.png` (1024×1024, PNG) sums up Friday 4 December 2026 in four stories,
chosen from that day's wire reports for breadth across regions and fields:

1. **Ukraine** — Russian strikes kill 8 in Ukraine, 4 at a Kyiv shopping centre.
2. **Gaza** — Some 500 international troops to deploy to Gaza within two months.
3. **United States** — Nvidia chief Jensen Huang admits chips were smuggled to China.
4. **Venezuela** — Edmundo González returns home after two years in exile.

The header names the day; each panel pairs a short headline with one sentence
a reader can verify from the day's reports. The globe art in the header was
generated in the build session; the poster layout, icons and all text were
drawn in the build session with PIL, so every word on the image is crisp.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`). The copy is
deterministic: both grader runs write identical bytes.

Run it:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
