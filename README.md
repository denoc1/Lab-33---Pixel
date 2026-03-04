# Lab-33---Pixel

### Overview
In this lab, you will work with a **2D array of objects** that represent a grayscale image.

Each `Pixel` stores a grayscale value from **0 to 255**:
- `0` = black  
- `255` = white  
- Values in between represent shades of gray  

You will write methods that traverse and manipulate a 2D array of `Pixel` objects.

---

## Provided Classes

### `Pixel` Class
Each `Pixel` object stores a grayscale value.

Methods available:
- `int getValue()`
- `void setValue(int val)`

---

### `GrayScaleImage` Class
Instance variable:
```
private Pixel[][] image;
```

The constructor and tester code are provided.

---

## Your Tasks

You will complete **TWO methods** in the `GrayScaleImage` class.

---

### 1. countColorInRow

```
public int countColorInRow(int row, int value)
```

Returns the number of pixels in the given row that have the specified grayscale value.

#### Example:
If row 0 contains:
```
100 120 100 255 100
```

Calling:
```
countColorInRow(0, 100)
```

Should return:
```
3
```

---

### 2. lighten

```
public void lighten(int amount)
```

Increases the value of **every pixel** in the image by `amount`.

- If a value exceeds **255**, it should be set to **255**.
- You must update each `Pixel` using its methods.

#### Example:
If a pixel has value 240 and `amount = 20`, the new value should be 255.

---

## Requirements

- Use `getValue()` and `setValue()` to interact with each `Pixel`  
- Do NOT create new arrays - you should be modifying the original array

---
