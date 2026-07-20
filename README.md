# OverTheWire — Junior Red Team Notes

Personal practice log across [OverTheWire](https://overthewire.org/) wargames. Using this as a small portfolio — not a full writeup dump, just short, honest notes on what each challenge asked, how I solved it, and what it taught me. The point is showing the habits (careful enumeration, not guessing, writing things down) rather than just listing answers.

Solved levels record their password/flag as proof-of-work — these are public, shared training boxes with no real assets behind them, and the goal here is showing method, not protecting a secret.

## Wargames

| Wargame | Status | Notes |
|---------|--------|-------|
| [Bandit](bandit/README.md) | Levels 0–13 done | Linux/SSH fundamentals — filesystem, permissions, filtering, encodings, compression |
| [Krypton](krypton/README.md) | Levels 0–2 done, 3 in progress | Classic crypto — encodings, ciphers, moving toward frequency analysis |
| [Natas](natas/README.md) | Levels 0–5 done | Basic web app pentesting — source leaks, exposed directories, header trust |

Each wargame folder is self-contained: a `README.md` with an overview and level index, level-by-level notes under `levels/`, and a `NOTES.md` with my running annotations/reflections.

## Structure

```
.
├── bandit/
│   ├── README.md
│   ├── NOTES.md
│   └── levels/
│       ├── level0.md
│       ├── ...
│       └── level12.md
├── krypton/
│   ├── README.md
│   ├── NOTES.md
│   └── levels/
│       ├── level0.md
│       ├── level1.md
│       ├── level2.md
│       └── level3.md
└── natas/
    ├── README.md
    ├── NOTES.md
    └── levels/
        ├── level0.md
        ├── ...
        └── level4.md
```

New wargames get added the same way: a new top-level folder, its own `README.md` + `levels/` + `NOTES.md`.
