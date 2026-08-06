# 📝 Solution: How Thousand Pages Become Ten Steps?

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-06

---

## Task 1: Concept Questions

### (a) Definition of an Algorithm

**Answer:**

> An algorithm is a step-by-step set of instructions used to solve a problem or complete a task. It provides a clear process to get the correct result efficiently.

---

### (b) Importance of Alphabetical Order (Sorted Data)

**Why sorting is required for Binary Search:**

> Binary Search requires sorted data because it compares the target value with the middle value and decides whether to search the left half or right half. Without sorting, it cannot determine which half should be removed.

**What happens if data is unsorted:**

> If data is not sorted, Binary Search will not work correctly because the algorithm may discard the half that contains the target data. In this case, we need to check each item using Linear Search.

---

# Task 2: Search Method Comparison

## (a) Linear Search

**How it works:**

> Linear Search checks each page one by one from the first page until it finds the required page. It is simple but becomes slow when the amount of data is large.

**Worst-case steps for 1,000 pages:**

> **1,000 steps**

---

## (b) Binary Search

**How it works:**

> Binary Search starts by opening the middle page. It compares the target page with the middle page, then removes half of the pages that cannot contain the answer. This process continues until the target page is found.

---

# Task 3: Step Reduction Calculation

## (a) Step-by-Step Reduction (Starting with 1,000 pages)

- **Step 1:** 1,000 ÷ 2 = `500` pages remaining
- **Step 2:** 500 ÷ 2 = `250` pages remaining
- **Step 3:** 250 ÷ 2 = `125` pages remaining
- **Step 4:** 125 ÷ 2 = `62.5` pages remaining
- **Step 5:** 62.5 ÷ 2 = `31.25` pages remaining
- **Step 6:** 31.25 ÷ 2 = `15.625` pages remaining
- **Step 7:** 15.625 ÷ 2 = `7.8125` pages remaining
- **Step 8:** 7.8125 ÷ 2 = `3.90625` pages remaining
- **Step 9:** 3.90625 ÷ 2 = `1.953125` pages remaining
- **Step 10:** 1.953125 ÷ 2 ≈ `1` page remaining

---

## (b) Total Steps for Binary Search

**Answer:**

> Binary Search takes approximately **10 steps** to find a page from 1,000 pages.

---

## (c) Impact on Large Datasets (Millions of Data)

**Answer:**

> Algorithm selection is very important when working with large datasets. Linear Search may require millions of steps because it checks every item one by one. Binary Search reduces the data size by half in every step, allowing it to search much faster. Efficient algorithms help computers process millions of records quickly and save time.

---
