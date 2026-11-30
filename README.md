<p align="center">
  <img src="wordle_banner.png" alt="Wordle Solver banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Data_Structure-Binary_Search_Tree-8957e5?style=for-the-badge" alt="BST">
  <img src="https://img.shields.io/badge/Tests-28_written-2ea043?style=for-the-badge" alt="Tests">
  <img src="https://img.shields.io/badge/Score-95%2F100-f0883e?style=for-the-badge" alt="Score">
</p>

<p align="center">
  <b>A binary search tree set built from scratch in C++. It powers a Wordle helper that finds the answer in about 3 guesses.</b><br>
  <sub>CS 251 · Data Structures · University of Illinois Chicago · Fall 2026</sub>
</p>

---

## 🎥 Demo

<!-- Edit this README on GitHub, drag your .mp4 onto the line below, and GitHub embeds it automatically. Or paste an unlisted YouTube link. -->
[![Watch the demo](wordle_banner.png)](https://youtu.be/_mNv8rvpCHs)  ▶️ **[Watch the 1-minute demo on YouTube](https://youtu.be/_mNv8rvpCHs)**

---

## 📊 At a Glance

| | |
|---|---|
| **What it is** | A `BSTSet<T>` (templated binary search tree) + a Wordle guess recommender built on top of it |
| **Word list** | 2,315 five-letter words loaded into the tree |
| **Best real run** | `raise` → `spelt` → `sheep`, **solved in 3 guesses** |
| **Testing** | 28 GoogleTest tests I wrote, including randomized tests against `std::set` |
| **Result** | 95 / 100 on the data-structure milestones; caught every buggy solution in the autograder |
| **Time** | About 9 hours of work over 3 days |
## 🧭 Overview

I built a **set data structure from scratch**: a binary search tree where every node stores **parent, left, and right** pointers. It supports insert, lookup, deep copy, sorted iteration, and all three deletion cases.

Then I used the tree in a **Wordle recommender**. Each turn it:
1. Takes the green / yellow / gray feedback you got from Wordle
2. Filters out every word that couldn't produce that feedback
3. Scores what's left by **information entropy** (how evenly a guess would split the remaining words)
4. Recommends the guess that tells you the most

<p align="center">
  <img src="wordle_funnel.png" alt="Candidate words shrinking from 2,315 to 1" width="100%">
</p>

## ⚙️ How It Works

<p align="center">
  <img src="bst_successor.png" alt="BST in-order successor walkthrough" width="100%">
</p>

The hardest piece was **iterating in sorted order without recursion**. Because each node knows its parent, `next()` can find the in-order successor directly:
- **Has a right child?** Go right once, then all the way left.
- **No right child?** Climb up until you arrive from a *left* child. That parent comes next.

```cpp
bool next(T& value) {
  if (curr == nullptr) {
    return false;
  }
  value = curr->value;

  if (curr->right != nullptr) {
    curr = findMin(curr->right);          // leftmost node of right subtree
  } else {
    while (curr->parent != nullptr && curr == curr->parent->right) {
      curr = curr->parent;                // climb until we come from a left child
    }
    curr = curr->parent;
  }
  return true;
}
```

| File | Role |
|---|---|
| `bstset.h` | `BSTSet<T>`: recursive insert / contains / clear / copy / to_string, `begin` + `next` iterator, 3-case `erase` |
| `bstset_tests.cpp` | 28 tests in 3 suites: Core (12), Augmented (8), Erase (8) |
| `wordle.cpp` | `load_words`, `get_pattern` (greens first, then yellows), `filter_words`, `recommend` |
| `wordle_main.cpp`, `server/`, `web/` | Terminal app and browser app at `localhost:8080` (provided by the course) |

**Tools:** C++ templates and pointers · recursion (pre-order copy, in-order print, post-order free) · GoogleTest / GoogleMock · AddressSanitizer · Make + clang++ · VS Code on WSL Ubuntu · Gradescope autograder

## 🗓️ Timeline

| When | What I did | Score |
|---|---|---|
| **Sat 10/31** | Read the project guide and docs | — |
| **Mon 11/2** | Wrote 12 Core tests first, then the Core code | 70 / 70 |
| **Tue 11/3** | Augmented: `remove_min`, `begin` / `next` iterator | 85 |
| **Tue 11/3** | Erase: leaf, one-child, and two-child deletion | 95 |
| **Tue 11/3** | Wrote the 4 Wordle functions | all 23 Wordle tests ✅ |

I worked **test-first** the whole way: write the tests for a milestone, watch them fail, then write the code to make them pass.

## 🐛 Bugs I Hit (and Fixed)

| Bug | Cause | Fix |
|---|---|---|
| 💥 Crash in `next()` at the root | `curr == curr->parent->right && curr->parent != nullptr` dereferenced a null parent | Put the null check **first**, since `&&` short-circuits |
| 🔤 Build broke after find-and-replace | Renaming `value` → `val` also hit the node member and the required function signatures | Reverted; renamed only inside my private helpers |
| 🧪 Correct code failed my tests | Two of my tests had wrong expected values | Fixed the tests. Tests can have bugs too |
| 📄 Autograder saw an empty file | Uploaded an unsaved `bstset.h` | Save and re-check before every submission |

## ✅ Results

- **95 / 100** on the data-structure milestones (Core 70/70 · Augmented 15/15 · Erase 10/10)
- My tests caught **every intentionally buggy implementation** in the autograder
- **All 23 Wordle tests passed**, including the full-dictionary game

```
Recommended guess: raise
Enter feedback (2 for green, 1 for yellow, 0 for gray): 00011
Remaining words: 41
------------------------------------
Recommended guess: spelt
Enter feedback (2 for green, 1 for yellow, 0 for gray): 21200
Remaining words: 2
------------------------------------
Recommended guess: sheep
Enter feedback (2 for green, 1 for yellow, 0 for gray): 22222
Impressive! You won in 3 guesses!
```

## ▶️ Running It

> 🔒 **Source code isn't posted publicly** because of UIC's academic integrity policy. It's available to recruiters on request.

```bash
make test_bst_all   # all BSTSet tests
make test_wordle    # Wordle tests
make run_wordle     # terminal recommender
make run_server     # web version → http://localhost:8080
```

---
<p align="center"><sub>Built by <a href="https://github.com/gioyama">Giorgi Kamarauli</a> · <a href="https://linkedin.com/in/giorgi-kamarauli">LinkedIn</a></sub></p>
