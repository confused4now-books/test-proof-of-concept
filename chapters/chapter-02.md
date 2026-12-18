---
title: "Chapter 2: Rendering check"
---

This test page checks that old versions in the book's history look as the page did. It links to [[chapters/chapter-01|Chapter 1]] and to [the platform's home page](https://confused4now.org).

| Measure | Value |
|---|---|
| Pages | 12 |
| Readers | 40 |

The mean is $\bar{x} = \frac{1}{n}\sum_i x_i$, and the variance in display form:

$$
s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
$$

```python
def mean(xs):
    return sum(xs) / len(xs)
```

> [!note] A callout
> Callouts render as boxes.

A footnote follows here.[^1]

[^1]: The footnote's first text.
