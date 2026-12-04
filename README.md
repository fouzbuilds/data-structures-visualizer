# DS NEXUS — GUI-Based Data Structures Project

An interactive frontend web application that visually demonstrates **Searching and Sorting Algorithms** with step-by-step animations, live code tracing, complexity analysis and a built-in benchmark lab.

> **Course Project:** Data Structures — GUI-Based Data Structures Project (Interactive Frontend Web Application)
> **Developed by:** Muhammad Fouz Khan — BS Artificial Intelligence, University of Layyah

---

## 🚀 How to Run (Windows / any OS)

No installation, no server, no internet needed — it is a single self-contained web page.

1. Download this repository (green **Code** button → **Download ZIP**) and extract it.
2. Open **`index.html`** in any modern browser (Chrome / Edge / Firefox).
3. Pick an algorithm, press **▶**, and watch it think.

Or clone it:

```bash
git clone https://github.com/fouzbuilds/data-structures-visualizer.git
```

---

## ✨ Features

- **Step-Tracer Engine v2** — every algorithm is written once as a step generator; the same engine drives the animation, the live counters and the benchmark, so the numbers on screen are always the algorithm's *real* counts, never estimates.
- **Full transport controls** — play / pause, step forward, step back, and a **timeline scrubber** to jump to any step of the run.
- **Live Code Tracer** — the executing line of code is highlighted in sync with the animation, with a plain-English narration of every step.
- **Live Telemetry** — comparisons, swaps/writes, array accesses and *measured* execution time (pure run, no animation overhead).
- **Complexity Card** — best / average / worst case time, space, stability and in-place status for every algorithm.
- **Dataset Studio** — custom data entry, array-size control, and preset patterns designed for viva demos: Random, Nearly Sorted, **Reversed (worst case)**, **Already Sorted (best case)**, Few Unique Values, Mountain.
- **Compare Lab** — one click races all six sorting algorithms on the *identical* dataset and charts comparisons, swaps/writes and time, with an automatic verdict.
- **Big-O Growth Chart** — measured comparisons plotted as input size doubles (n = 10 → 320, log₂ scale): quadratic curves explode, n·log n curves stay flat.
- **Searching Arena** — Linear Search and Binary Search with lo / mid / hi pointer visualisation and probe counting.
- **Extras** — optional sound FX (pitch follows bar height), keyboard shortcuts (`Space`, `←`, `→`, `R`), zero dependencies, works fully offline.

## 📚 Algorithms Implemented

| Algorithm | Best | Average | Worst | Space | Stable |
|---|---|---|---|---|---|
| Bubble Sort (early-exit) | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort (Lomuto partition) | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Linear Search | O(1) | O(n) | O(n) | O(1) | — |
| Binary Search | O(1) | O(log n) | O(log n) | O(1) | — |

## 🛠 Tech

Pure **HTML + CSS + JavaScript** in a single `index.html` — no frameworks, no build step, no CDN. Canvas is used only for the two lab charts.

## 📂 Structure

```
index.html   — the complete application (UI + Step-Tracer engine + 8 algorithms + Compare Lab)
README.md    — this file
```

---

*Built for learning Data Structures by watching them work — every comparison, every swap, every probe.*
