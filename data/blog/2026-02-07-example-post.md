---
title: Example Post: Long-Form Notes
slug: example-post
date: 2026-02-07
eyebrow: Notes
summary: A placeholder post demonstrating long-form markdown — headings, math, code, tables, and diagrams — for a template site.
tags: [template, notes, markdown]
---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent sed tincidunt
sem. Integer ultricies nibh id turpis vehicula, non aliquet tortor vulputate.
This is a template post: replace the prose with your own writing. Everything
below shows a feature the blog renderer supports.

[Download Placeholder Document](../assets/placeholders/document-placeholder.pdf)

## Math

Inline math works with `$...$`, for example $a^2 + b^2 = c^2$. Display math uses
`$$...$$`:

$$
\int_a^b f'(t)\,dt = f(b) - f(a).
$$

## Code

Fenced code blocks are highlighted and get a copy button.

```python
# Placeholder example snippet
def example(n):
    return [i * i for i in range(n)]


print(example(3))
```

## Tables

| Symbol | Meaning        | Example |
| ------ | -------------- | ------- |
| $x$    | input variable | `x = 1` |
| $y$    | output value   | `y = 2` |
| $f$    | mapping        | `y = f(x)` |

## A diagram

```mermaid
flowchart LR
  data[Data] --> build[Build]
  build --> dist[dist/]
  dist --> deploy[Deploy]
```

## A checklist

- [x] Replace the title and summary.
- [x] Swap in your own sections.
- [ ] Delete this template post when you are done.

## Conclusion

Donec sagittis, ligula vitae feugiat posuere, tortor nibh congue est, ac aliquet
quam nulla at ipsum. Suspendisse in mattis nibh.
