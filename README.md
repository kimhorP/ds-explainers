# ds-explainers

Short, practical explainers on data science and AI concepts, written for LinkedIn and Medium, with runnable code and plots behind each one.

**Status:** concept, not built yet. This README is a first pass and will be revised.

## Problem

Most data science and AI explainers online are either too abstract (definitions with no code) or too long (deep tutorials). People scrolling LinkedIn or reading Medium want a concept explained in a few minutes, backed by a small example they can run and see. Building that post usually means a throwaway script, a notebook, and a plot that get lost after publishing.

## How it works

1. A concept idea gets its own folder named after the idea, for example `shap-vs-permutation-importance/`.
2. That folder holds everything for the post: the Python script or notebook, the output plots, and the draft or published text.
3. The code is kept small enough to read in one sitting and produces at least one clear plot or number the post can reference.
4. The write-up goes out on LinkedIn or Medium, and the folder stays as the reproducible source behind it.

## Scope

In:
- Short English explainer posts on data science and AI concepts.
- One folder per idea, containing code, outputs, and the post draft.
- Runnable Python scripts or notebooks that produce the plots used in the post.

Out:
- A reusable library or package.
- Long-form courses or video content.
- Khmer-language posts in v1.

## Planned stack

- Python scripts or Jupyter notebooks per idea folder.
- matplotlib for output plots saved next to the code.
- Markdown drafts for LinkedIn and Medium.
