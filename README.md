# sort.vt — Vortex Sorting & Searching Library

> A single-file collection of classic sorting algorithms and search functions for the Vortex scripting language. Every function returns a new list and never mutates its input.

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## Features

- ✅ **Comparison sorts** — bubble, insertion, selection, merge, quick
- ✅ **Integer sort** — `counting_sort` for small integer ranges
- ✅ **Convenience** — `sort` (stable merge sort), `sort_desc`, `reverse`, `is_sorted`
- ✅ **Search** — `linear_search` and `binary_search` (returns the index or `-1`)
- ✅ **Non-destructive** — every function copies its input
- ✅ **Single file** — no build step required; just `import sort;`

---

## Quick Start

`sort.vt` is a **single-file module**; copy `src/main.vt` into your project as `sort.vt`:

```
my_project/
    main.vt
    sort.vt
```

```vt
import sort;

auto xs = [5.0, 1.0, 4.0, 2.0, 8.0];

print(sort.sort(xs));                         # [1, 2, 4, 5, 8]
print(sort.sort_desc(xs));                    # [8, 5, 4, 2, 1]
print(sort.is_sorted(sort.sort(xs)));         # true
print(sort.binary_search(sort.sort(xs), 4.0)); # 2
```

---

## API Reference

### Sorting

| Function | Returns | Description |
| --- | --- | --- |
| `sort(xs)` | `list` | Stable merge sort (recommended default) |
| `sort_desc(xs)` | `list` | Descending order |
| `bubble(xs)` | `list` | Bubble sort, O(n²) |
| `insertion(xs)` | `list` | Insertion sort, O(n²), stable |
| `selection(xs)` | `list` | Selection sort, O(n²) |
| `merge_sort(xs)` | `list` | Merge sort, O(n log n), stable |
| `quick_sort(xs)` | `list` | Three-way quick sort, average O(n log n) |
| `counting_sort(xs)` | `list` | Counting sort for integers with a small range, O(n + k) |

```vt
auto xs = [5.0, 1.0, 4.0, 2.0, 8.0, 1.0];
print(sort.insertion(xs));    # [1, 1, 2, 4, 5, 8]
print(sort.quick_sort(xs));   # [1, 1, 2, 4, 5, 8]
print(sort.sort_desc(xs));    # [8, 5, 4, 2, 1, 1]
```

### Helpers

| Function | Returns | Description |
| --- | --- | --- |
| `is_sorted(xs)` | `bool` | `true` when non-decreasing |
| `reverse(xs)` | `list` | Reversed copy |

```vt
print(sort.is_sorted([1.0, 2.0, 3.0]));   # true
print(sort.reverse([1.0, 2.0, 3.0]));     # [3, 2, 1]
```

### Searching

| Function | Returns | Description |
| --- | --- | --- |
| `linear_search(xs, target)` | `long` | First matching index, or `-1` |
| `binary_search(xs, target)` | `long` | Index in a **sorted** list, or `-1` |

```vt
auto xs = [1.0, 2.0, 4.0, 5.0, 8.0];
print(sort.linear_search(xs, 4.0));   # 2
print(sort.binary_search(xs, 4.0));   # 2
print(sort.binary_search(xs, 3.0));   # -1
```

### Sorting Comparison

| Algorithm | Average time | Worst time | Stable | Notes |
| --- | --- | --- | --- | --- |
| Bubble | O(n²) | O(n²) | yes | Educational use only |
| Insertion | O(n²) | O(n²) | yes | Fast for nearly sorted input |
| Selection | O(n²) | O(n²) | no | Minimal swaps |
| Merge | O(n log n) | O(n log n) | yes | Uses extra memory |
| Quick (3-way) | O(n log n) | O(n²) | no | Handles duplicates well |
| Counting | O(n + k) | O(n + k) | yes | Integers only; `k = max - min + 1` |

---

## Examples

### Sorting Records by One Field

Vortex lists are flat, so extract the key, sort it, then map back by index:

```vt
import sort;

auto scores = [72.0, 95.0, 81.0, 95.0, 60.0];
auto sorted = sort.sort(scores);
print(sorted);   # [60, 72, 81, 95, 95]
```

### Checking and Searching

```vt
import sort;

auto xs = [1.0, 3.0, 5.0, 7.0, 9.0];
bool ok = sort.is_sorted(xs);
print(ok);                                # true
print(sort.binary_search(xs, 7.0));       # 3
print(sort.binary_search(xs, 4.0));       # -1
```

### Descending Top-N

```vt
import sort;

auto revenue = [120.0, 300.0, 90.0, 500.0, 250.0];
auto desc = sort.sort_desc(revenue);
long n = 3;
long i = 0;
while (i < n) {
    print(desc[int(i)]);
    i = i + 1;
}
# 500
# 300
# 250
```

### Counting Sort on Ages

```vt
import sort;

auto ages = [34.0, 19.0, 42.0, 19.0, 25.0];
print(sort.counting_sort(ages));   # [19, 19, 25, 34, 42]
```

---

## Design Notes

### Copies, Not In-Place

Every function builds and returns a new `list`; the caller's list is never reordered. This makes the library safe to use with shared data.

### Counting Sort Constraints

`counting_sort` allocates `max - min + 1` counters, so it is only appropriate when the value range is small. It truncates non-integer values to `long` before counting and appends results as numbers.

### Binary Search Precondition

`binary_search` assumes the list is sorted in **non-decreasing** order. On unsorted input the result is unspecified — call `is_sorted` first when in doubt.

### Integer Index Handling

All internal indices are converted with `int(...)` before list access. This avoids 64-bit unsigned wrap-around when an index variable would otherwise become negative (for example `len(xs) - 1` on an empty list).

### Dependencies

No imports beyond the language core. No external DLLs and no build step.

---

## License

GNU Lesser General Public License v3.0 — see [LICENSE](LICENSE).

---

## Contributing

Issues and PRs are welcome. When submitting, please:

1. Keep `src/main.vt` as a **single file**
2. Verify behaviour with the `vortex` interpreter before opening a PR
3. Keep existing function signatures stable — they are part of the public API

---

## See Also

- [Vortex main repository](https://www.github.com/i8doney/vortex)
- [Vortex language reference](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex usage guide](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs library repository](https://www.github.com/i8donkey/vortex-libs)
