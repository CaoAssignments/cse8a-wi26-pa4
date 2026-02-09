# CSE 8A Winter 2026 PA4

**Due Date: Sunday, February 15, 2026, 11:59 PM PST**

## Provided Files
None

## File(s) to Submit
- `temperature_process.py`

(Details on how to submit your files can be found below)

---

## Part 1. Overview (100 points)

In this programming assignment, you will implement three separate Python functions inside a single file: `temperature_process.py` to process San Diego temperature data.

This PA is designed to help you practice:
- Working with **lists**
- Using **loops** to process data
- Handling **edge cases** (like empty lists)
- Basic statistics processing.

Each function will be tested independently on Gradescope.

### Overview of the Three Functions

1. **`compute_median(temperatures)`**
   Returns the median (middle value) of a list of temperatures.

2. **`compute_standard_deviation(temperatures)`**
   Returns the **population** standard deviation of a list of temperatures.

3. **`longest_consecutive_sequence(temperatures, threshold)`**
   Returns the length of the **longest consecutive streak** of days where the temperature is **strictly greater than** a threshold.

---

## Part 2. Function 1: `compute_median` (25 points)

### Part 2.1 Task Description

Write a function `compute_median(temperatures)` that takes in a list of numbers (`int` or `float`) and returns the **median**.

Rules:
- If the list is empty, return `None`.
- Otherwise:
  - Sort the list from smallest to largest.
  - If the length is odd: return the middle value.
  - If the length is even: return the average of the two middle values.

### Part 2.2 Implementation Details

In `temperature_process.py`, define:

```python
def compute_median(temperatures):
    # If empty, return None

    # Sort the data

    # If odd length: return middle element

    # If even length: return average of two middle elements
```

For sorting the list, you can use `sorted` or `.sort()`, for more information, see https://github.com/CaoAssignments/cse8a-wi26-pa4/blob/main/PA4%20Lab.md#part-1-sorting-a-list

For this assignment, directly calling existing library functions (i.e. `numpy.median`) is not allowed.

### Part 2.3 Examples

```python
compute_median([75, 80, 85])  # 80
compute_median([75, 85]) # 80
compute_median([]) # None
compute_median([75, 81, 61, 90, 85, 70, 95]) #81
```

---

## Part 3. Function 2: `compute_standard_deviation` (25 points)

### Part 3.1 Task Description

We want to compute the standard deviation of the San Diego temperature data to understand how variable the weather can be. Write a function `compute_standard_deviation(temperatures)` that returns the **population standard deviation** of the input list of temperatures.

In simple terms: first compute the **mean** (average value). Then, for each temperature, measure how far it is from the mean, square that distance, and average those squared distances (divide by `n`) to compute the **variance**. Finally, take the square root (hint: use `**0.5`) of that average to get the **standard deviation**.


Important definitions (suppose we have a list of length $n$ : $[x_{0}, x_{1}, ... , x_{n-1}]$ ):
- Population mean:

$$
  \text{mean} = \frac{\sum x_i}{n}
$$

- Population variance:

$$
  \text{variance} = \frac{\sum (x_i - \text{mean})^2}{n}
$$

- Standard deviation:

$$
  \text{std} = \sqrt{\text{variance}}
$$


Rules:
- If the list is empty, return `None`.

### Part 3.2 Implementation Details

In `temperature_process.py`, define:

```python
def compute_standard_deviation(temperatures):
    # If empty, return None

    # Compute the mean (average)

    # Compute the variance (average of squared differences)

    # Return the square root of variance
```

For computing the square root of a number `n`, you can use `math.sqrt(n)` or `n**0.5`.

For this assignment, directly calling existing library functions (i.e. `numpy.std`) is not allowed.

### Part 3.3 Examples

```python
compute_standard_deviation([]) # None
compute_standard_deviation([80, 80]) # 0

# A small hand-checkable example:
# mean = 75.5
# squared differences = (75-75.5)^2 + (76-75.5)^2 + (75-75.5)^2 + (76-75.5)^2
#                    = 0.25 + 0.25 + 0.25 + 0.25 = 1.0
# variance = 1.0 / 4 = 0.25
# std = sqrt(0.25) = 0.5
compute_standard_deviation([75, 76, 75, 76]) # 0.5
```

---

## Part 4. Function 3: `longest_consecutive_sequence` (50 points)

### Part 4.1 Task Description

Write a function `longest_consecutive_sequence(temperatures, threshold)` that returns the length of the **longest consecutive streak** of days where:

- temperature is **strictly greater than** `threshold`
- “consecutive” means **next to each other in the list** (adjacent days)

Rules:
- If the list is empty, return `0`.

### Part 4.2 Implementation Details

In `temperature_process.py`, define:

```python
def longest_consecutive_sequence(temperatures, threshold):
    # If empty, return 0

    # Use a loop:
    # - keep track of current streak length
    # - keep track of the maximum streak length seen so far
    # - reset current streak when temperature is NOT > threshold

    # Return the maximum streak length
```

To keep track of the maximum streak length seen so far, you can use an `if` check or a `max()` call.

### Part 4.3 Examples

```python
longest_consecutive_sequence([78, 72, 82, 80, 79, 70], 75)  # 3

longest_consecutive_sequence([78, 72, 68, 84, 85, 78], 80)  # 2
```

---

## Part 5. Submission

When you are ready, submit your code to Gradescope.

**You must submit this file:**
- `temperature_process.py`

The file name must match exactly to pass the autograder.

### How to Submit to Gradescope

1. Go to Gradescope and find the PA4 assignment
2. Upload `temperature_process.py`
3. Click "Submit"
4. Wait for the autograder to run

### Understanding Your Results

This PA uses **20 test cases total**:
- 5 tests for `compute_median` (25 points)
- 5 tests for `compute_standard_deviation` (25 points)
- 10 tests for `longest_consecutive_sequence` (50 points)
- Each function will have one hidden test (5 points each)

If you fail a test case, Gradescope feedback may show:
- The test name
- The input parameters
- The expected output
- Your output

You can submit multiple times. Use the feedback to debug and improve your code.

When you pass all public test cases, you should receive most of the points. Hidden tests help us check additional edge cases and discourage hard-coding.
