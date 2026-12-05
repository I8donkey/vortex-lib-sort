# sort.vt — Vortex 排序与查找库

> 面向 Vortex 脚本语言的单文件经典排序算法与查找函数集合。所有函数都返回新列表，绝不修改传入的列表。

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## 特性

- ✅ **比较排序** — 冒泡、插入、选择、归并、快速
- ✅ **整数排序** — `counting_sort`，适合取值范围较小的整数
- ✅ **便捷函数** — `sort`（稳定归并排序）、`sort_desc`、`reverse`、`is_sorted`
- ✅ **查找** — `linear_search` 与 `binary_search`（返回下标或 `-1`）
- ✅ **非破坏性** — 所有函数都会复制输入
- ✅ **单文件** — 无需构建，`import sort;` 即可使用

---

## 快速开始

`sort.vt` 是一个**单文件模块**：把 `src/main.vt` 复制到你的工程中并命名为 `sort.vt`：

```
my_project/
    main.vt
    sort.vt
```

```vt
import sort;

auto xs = [5.0, 1.0, 4.0, 2.0, 8.0];

print(sort.sort(xs));                          # [1, 2, 4, 5, 8]
print(sort.sort_desc(xs));                     # [8, 5, 4, 2, 1]
print(sort.is_sorted(sort.sort(xs)));          # true
print(sort.binary_search(sort.sort(xs), 4.0)); # 2
```

---

## API 参考

### 排序

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `sort(xs)` | `list` | 稳定归并排序（推荐的默认选择） |
| `sort_desc(xs)` | `list` | 降序 |
| `bubble(xs)` | `list` | 冒泡排序，O(n²) |
| `insertion(xs)` | `list` | 插入排序，O(n²)，稳定 |
| `selection(xs)` | `list` | 选择排序，O(n²) |
| `merge_sort(xs)` | `list` | 归并排序，O(n log n)，稳定 |
| `quick_sort(xs)` | `list` | 三路快速排序，平均 O(n log n) |
| `counting_sort(xs)` | `list` | 计数排序，适合小范围整数，O(n + k) |

```vt
auto xs = [5.0, 1.0, 4.0, 2.0, 8.0, 1.0];
print(sort.insertion(xs));    # [1, 1, 2, 4, 5, 8]
print(sort.quick_sort(xs));   # [1, 1, 2, 4, 5, 8]
print(sort.sort_desc(xs));    # [8, 5, 4, 2, 1, 1]
```

### 辅助函数

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `is_sorted(xs)` | `bool` | 非递减时返回 `true` |
| `reverse(xs)` | `list` | 反转后的副本 |

```vt
print(sort.is_sorted([1.0, 2.0, 3.0]));   # true
print(sort.reverse([1.0, 2.0, 3.0]));     # [3, 2, 1]
```

### 查找

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `linear_search(xs, target)` | `long` | 第一个匹配的下标，未找到返回 `-1` |
| `binary_search(xs, target)` | `long` | 在**已排序**列表中的下标，未找到返回 `-1` |

```vt
auto xs = [1.0, 2.0, 4.0, 5.0, 8.0];
print(sort.linear_search(xs, 4.0));   # 2
print(sort.binary_search(xs, 4.0));   # 2
print(sort.binary_search(xs, 3.0));   # -1
```

### 算法对比

| 算法 | 平均时间 | 最坏时间 | 稳定 | 备注 |
| --- | --- | --- | --- | --- |
| 冒泡 | O(n²) | O(n²) | 是 | 仅适合教学 |
| 插入 | O(n²) | O(n²) | 是 | 近乎有序时很快 |
| 选择 | O(n²) | O(n²) | 否 | 交换次数最少 |
| 归并 | O(n log n) | O(n log n) | 是 | 需要额外内存 |
| 快速（三路） | O(n log n) | O(n²) | 否 | 对重复元素友好 |
| 计数 | O(n + k) | O(n + k) | 是 | 仅整数；`k = max - min + 1` |

---

## 示例

### 按字段排序

Vortex 的列表是扁平的，先提取键排序，再按下标映射回原数据：

```vt
import sort;

auto scores = [72.0, 95.0, 81.0, 95.0, 60.0];
auto sorted = sort.sort(scores);
print(sorted);   # [60, 72, 81, 95, 95]
```

### 检查与查找

```vt
import sort;

auto xs = [1.0, 3.0, 5.0, 7.0, 9.0];
bool ok = sort.is_sorted(xs);
print(ok);                                # true
print(sort.binary_search(xs, 7.0));       # 3
print(sort.binary_search(xs, 4.0));       # -1
```

### 降序取前 N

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

### 年龄计数排序

```vt
import sort;

auto ages = [34.0, 19.0, 42.0, 19.0, 25.0];
print(sort.counting_sort(ages));   # [19, 19, 25, 34, 42]
```

---

## 设计说明

### 复制而非原地排序

所有函数都会构建并返回新 `list`，不会重排调用方的列表，因此可以安全地与共享数据一起使用。

### 计数排序的约束

`counting_sort` 会分配 `max - min + 1` 个计数器，因此只适合取值范围较小的情况。它先把非整数截断为 `long` 再计数，结果以数值形式追加。

### 二分查找的前置条件

`binary_search` 假设列表按**非递减**顺序排列；对无序输入结果未定义，必要时先用 `is_sorted` 检查。

### 整数下标的处理

所有内部下标在访问列表前都会用 `int(...)` 转换，避免索引变量变为负数时发生 64 位无符号回绕（例如对空列表求 `len(xs) - 1`）。

### 依赖

除语言核心外无任何依赖。没有外部 DLL，也没有构建步骤。

---

## 许可证

GNU Lesser General Public License v3.0 — 见 [LICENSE](LICENSE)。

---

## 贡献

欢迎提交 Issue 与 PR。提交时请：

1. 保持 `src/main.vt` 为**单文件**
2. 提交前用 `vortex` 解释器验证行为
3. 保持现有函数签名稳定（属于公共 API）

---

## 另见

- [Vortex 主仓库](https://www.github.com/i8doney/vortex)
- [Vortex 语言参考](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex 使用指南](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs 库仓库](https://www.github.com/i8donkey/vortex-libs)
