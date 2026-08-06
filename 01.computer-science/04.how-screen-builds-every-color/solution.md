# 📝 Assignment 04: How Screen Builds Every Color?

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-06

---

## Task 1. Concept Questions

### (a) Explain briefly how a computer screen creates various colors using only Red, Green, and Blue light.

**Answer:**

> A computer screen creates different colors by combining three types of light: Red, Green, and Blue (RGB). Each color channel can have different brightness levels. By mixing these three colors in different amounts, the screen can produce millions of colors. For example, Yellow is created by combining Red and Green light, while White is created by combining full intensity of Red, Green, and Blue together.

---

### (b) Why does standard digital color use 8 bits (1 byte) per color channel (R, G, B)? How many total color channels are in a standard pixel, and how many total bits does a full RGB pixel use?

**Answer:**

> Digital color uses 8 bits (1 byte) per color channel because 8 bits can represent 256 different values (0–255). A standard RGB pixel contains 3 color channels: Red, Green, and Blue. Each channel uses 8 bits, so a full RGB pixel uses:
>
> **8 bits × 3 channels = 24 bits per pixel (3 bytes per pixel).**

---

# Task 2. RGB Values & Hex Codes

## (a) RGB Values

**Pure Red:**

```
RGB(255, 0, 0)
```

**Pure White:**

```
RGB(255, 255, 255)
```

**Pure Black:**

```
RGB(0, 0, 0)
```

---

## (b) Hex Code Conversion

Given:

```
RGB(255, 0, 0)
```

Conversion:

- Red = 255 → FF
- Green = 0 → 00
- Blue = 0 → 00

**Answer:**

```
#FF0000
```

---

# Task 3. Resolution & Image Memory Calculation

Given:

- Resolution = **1920 × 1080 pixels**
- Color depth = **24-bit True Color**
- Memory per pixel = **3 Bytes**

---

## (a) Total Number of Pixels

Calculation:

```
1920 × 1080 = 2,073,600 pixels
```

**Answer:**

> The image contains **2,073,600 pixels**.

---

## (b) Total Raw File Size in Bytes

Calculation:

```
Total Pixels × Bytes per Pixel

= 2,073,600 × 3

= 6,220,800 Bytes
```

**Answer:**

> The total raw file size is **6,220,800 Bytes**.

---

## (c) Convert Size into Megabytes (MB)

Given:

```
1 MB = 1,048,576 Bytes
```

Calculation:

```
6,220,800 ÷ 1,048,576

≈ 5.93 MB
```

**Answer:**

> The uncompressed image size is approximately **5.93 MB**.

---
