# PROPL Authors Atlas

**Open the atlas: https://atlas-science.github.io/PROPL_atlas/**

A map of the people of **PROPL, the Workshop on Programming for the Planet**: a workshop on programs that help to study the climate and nature.

- Every circle is a person who took part in PROPL.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at PROPL.
Type a name or a word of a title in the search box.

## Where it was held

PROPL has its own organizers. It met with POPL in 2024, with ICFP and SPLASH in 2025, and with PLDI in 2026.

| Host | Conference | Years in this atlas |
|---|---|---|
| POPL | The ACM SIGPLAN Symposium on Principles of Programming Languages | 2024 |
| SPLASH | The ACM SIGPLAN Conference on Systems, Programming, Languages, and Applications: Software for Humanity | 2025 |
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2026 |

## Where the data come from

- The programme comes from the pages of the workshop (https://popl24.sigplan.org/home/propl-2024, https://conf.researchr.org/home/icfp-splash-2025/propl-2025, https://pldi26.sigplan.org/home/propl-2026). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
