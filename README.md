# One Hero, Three Bins

[![Site check](https://github.com/c1t1zen1/design-versioning-guide/actions/workflows/site-check.yml/badge.svg)](https://github.com/c1t1zen1/design-versioning-guide/actions/workflows/site-check.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/read%20it-GitHub%20Pages-2ea44f?logo=github)](https://c1t1zen1.github.io/design-versioning-guide/)

**A versioning system for design work:** Blender models, renders, video and showcase pages. It keeps exactly one obvious "current best" for every asset and archives the rest without ever deleting history.

**📖 Read the guide → [c1t1zen1.github.io/design-versioning-guide](https://c1t1zen1.github.io/design-versioning-guide/)**

## The idea in one diagram

```mermaid
flowchart LR
    subgraph WIP["🧪 wip/  (exploring)"]
        v12["robbie-v12"]
    end
    subgraph HERO["⭐ hero/  (exactly one per asset)"]
        h["robbie  ← currently v11"]
    end
    subgraph ARCHIVE["🗄️ archive/  (frozen history)"]
        a["robbie-v02 … v10"]
    end
    v12 -- "promote when it beats the hero" --> h
    h -- "retire: the old hero moves here" --> a
    h -. "git tag robbie-v11" .-> tag(("🏷️ milestone tag"))
```

> [!IMPORTANT]
> **The hero contract:** every asset has exactly **one** hero. The hero is a *place*, not a version number you have to remember.

## What's inside the guide

| # | Section | # | Section |
|---|---|---|---|
| 01 | The problem, named: bin bloat and hero blindness | 08 | Git strategy: what lives where, plus milestone tags |
| 02 | One hero per asset | 09 | Blender notes: link while exploring, append for the hero |
| 03 | The three-bin rule | 10 | Showcase pages: hero first, history folded |
| 04 | Folder blueprint: before and after | 11 | The archive ritual: five steps when a new hero lands |
| 05 | Naming conventions, with a live filename checker | 12 | Anti-patterns: the hall of shame |
| 06 | The version lifecycle | 13 | Migration plan: from a flat pile to three bins |
| 07 | `VERSIONS.md`: the version ledger | | |

<details>
<summary><b>Folder blueprint at a glance</b></summary>

```text
robbie/
├── hero/              ← the one current best (today: v11)
│   └── robbie.blend
├── wip/               ← active exploration, disposable
│   └── robbie-v12.blend
├── archive/           ← every retired hero, never deleted
│   ├── robbie-v02.blend
│   └── …
└── VERSIONS.md        ← ledger: what changed, why it won
```

</details>

## 3D preview

GitHub renders STL files in an interactive 3D viewer. Open [`examples/three-bins.stl`](examples/three-bins.stl) to orbit a tiny model of the system: three bins, with the hero sitting on top of the middle one.

## Run it locally

It's a single self-contained `index.html` with no build step:

```bash
python3 -m http.server 8000
```

## License

The guide is licensed [CC BY 4.0](LICENSE). Share and adapt it freely, with credit.
