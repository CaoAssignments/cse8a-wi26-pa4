# CSE 8A PA4 Lab

February 10, 2026

---

## Introduction

Welcome to your PA4 Lab!

Today you will learn about advanced list processing. You will practice sorting lists without modifying the original data, and you will learn a very common pattern in computer science: scanning a list to find consecutive runs (or "streaks").

These are the core building blocks you'll need to complete PA4 successfully!

---

## Learning Goals
By the end of this lab, you will be able to:

- Use `sorted()` to create a new sorted list

- Use `reverse=True` to sort in descending order

- Explain the difference between `sorted(...)` and `.sort()`

- Count "consecutive runs" in a list

## Part 1: Sorting a List

Sorting is a critical and useful technique in computer science, and it is often the very first step of a lot of applications and algorithms. In Python, there are mainly two ways of sorting a list: `sorted(...)` and `.sort()`. Let's understand the difference between these two ways. You can type these out in IDLE and try out the examples!

1. `sorted(...)` returns a **new**, **sorted** list. This function takes a list, makes a copy of it, sorts the copy, and returns it. The original list stays the same. This is usually safer.

```python
scores = [12, 5, 18, 7]
new_scores = sorted(scores)

print(scores)      # [12, 5, 18, 7]   <-- Original is unchanged!
print(new_scores)  # [5, 7, 12, 18]   <-- This is the new sorted list
```

2. `.sort()` sorts the list by **changing** the original list. This method modifies the list directly.

```python
scores = [12, 5, 18, 7]
scores.sort()
print(scores)  # [5, 7, 12, 18]   <-- The original is changed forever
```

By default, both sorting functions sort the list into ascending orders (the value gets larger from left to right). Sometimes we may want to sort the list in descending order, we can use `reverse` to achieve that.

```python
scores = [12, 5, 18, 7]
# using sorted() to create a new sorted list
new_scores = sorted(scores, reverse=True)
print(new_scores)  # [18, 12, 7, 5]


# using .sort() to change the list
scores.sort(reverse=True)
print(scores)  # [18, 12, 7, 5]
```


## Part 2: Practice using `sorted`

Let's practice using `sorted()` to create a new sorted list and use the sorted list to find the second smallest.


### Task
Some online shopping websites show you the second smallest price of a product. In this task, you will write a function that takes in a list of numbers and returns the second smallest number in the list. You can use `sorted()` to create a new sorted list and return the second element of the sorted list.

Example: if the input list is `[5, 2, 9, 1, 5, 6]`, the second smallest number is `2`.
### Guided Steps
### Step 1: Define Your Functions

Create a file called `pa4_lab.py` and write the function defintion:

- Function name: `second_smallest`
- Parameters: `lst` (a list of integers)
- Returns: the second smallest integer in the list. If the list has fewer than 2 elements, return `None`.


### Step 2: Use `sorted()`!

Inside your function:

```python
def second_smallest(lst):
    # TODO: Check if the list has fewer than 2 elements. If so, return None.

    # TODO: use sorted() to create a new sorted list from lst

    # TODO: return the second element of the sorted list
```

### Step 3: Test Your Function

Test your function with the below test cases, you can add more test cases to make sure your function works correctly!

```python
print(second_smallest([5, 2, 9, 1, 5, 6])) # Output: 2
print(second_smallest([3])) # Output: None
print(second_smallest([10, 20, 5, 15])) # Output: 10
print(second_smallest([1, 1, 1, 1])) # Output: 1
print(second_smallest([])) # Output: None
```

Expected Results:
- Test 1: 2
- Test 2: None
- Test 3: 10
- Test 4: 1
- Test 5: None


## Part 3: Counting Consecutive Runs

(This is a very important pattern in problem solving and understanding it helps greatly with PA4!)

### The "Combo" Game

Imagine a game where `True` is a hit and `False` is a miss. A combo is a **streak** of hits

Example Game:
- `plays = [True, True, False, True]`: 2 Combos (a hit, followed by another hit, then a miss, then a hit, total of 2 combos)
- `plays = [True, False, True, True]`: 2 Combos (a hit, then a miss, then a hit, followed by another hit, total of 2 combos)
- `plays = [False, False, True, False]`: 1 Combo (a miss, then a miss, then a hit, then a miss, total of 1 combo)
- `plays = [True, True, True, True]`: 1 Combo (a hit, followed by another hit, then another hit, then another hit, total of 1 long combo)
- `plays = [False, False, False, False]`: 0 Combos (a miss, then a miss, then a miss, then a miss, total of 0 combos)

To find the number of combos, we need to find the start of each combo. A combo starts when we have a hit (True) that is either the first element of the list or is immediately after a miss (False). We also need to keep track of the number of combos we have found so far.


### Finding the Start of a Combo

We need to loop through the list and decide: "Is this the start of a new combo?"

```plaintext
Index:      0       1       2       3
Value:    [True,   True,   False,  True]
            ^       ^       ^       ^
            |       |       |       |
Logic:    START!   Cont.   Miss    START!
```

**The Rules for a "Start":** A hit (True) is the start of a combo if:
- It is the first element of the list, OR
- The previous element is a miss (False): We can use the condition `plays[i-1] == False` to check this.

## Part 4: Practice Counting Combos

Now let's turn the above logic into code!

### Task
Write a function `count_combos(plays)` that takes in a list of booleans and returns the number of combos (streaks of hits) in the list.

### Guided Steps

### Step 1: Define Your Function
In your `pa4_lab.py` file, write the function definition:
- Function name: `count_combos`
- Parameters: `plays` (a list of booleans)
- Returns: the number of combos (streaks of hits) in the list.

### Step 2: Implement the Logic
Use a for loop to iterate through the list and count the number of combos based on the rules we discussed.

```python
def count_combos(plays):
    # TODO: create a count variable to keep track of the number of combos

    # TODO: loop through the list of plays using a for loop

        # for each play, check if it is a hit (True) and if it is the start of a combo:
        # if it is the start of a combo, increment the count variable

    #  TODO: return the count variable
```

### Step 3: Test Your Function

Test your function with the below test cases, you can add more test cases to make sure your function works correctly!

```python
print(count_combos([True, True, False, True])) # Output: 2
print(count_combos([True, False, True, True])) # Output: 2
print(count_combos([False, False, True, False])) # Output: 1
print(count_combos([True, True, True, True])) # Output: 1
print(count_combos([False, False, False, False])) # Output: 0
```

Expected Results:
- Test 1: 2
- Test 2: 2
- Test 3: 1
- Test 4: 1
- Test 5: 0

## Part 5: Lab Quiz (~15 minutes)

Make sure to review the lab activity today! The lab quiz will test material based on what you learned in this lab.


## Challenge Problem: Top K Largest Elements
In this problem, let's try to practice using `sorted()` and `reverse=True` to find the top K largest elements in a list.

### Task
Write a function `top_k_largest(lst, k)` that takes in a list of integers `lst` and an integer `k`, and returns a list of the top `k` largest integers in the list. The returned list should be sorted in descending order (largest to smallest).

### Example
```python
print(top_k_largest([3, 1, 4, 1, 5, 9], 3)) # Output: [9, 5, 4]
print(top_k_largest([10, 20, 5, 15], 2)) # Output: [20, 15]
print(top_k_largest([1, 1, 1, 1], 2)) # Output: [1, 1]
print(top_k_largest([5, 4, 3, 2, 1], 5)) # Output: [5, 4, 3, 2, 1]
```

### Guided Steps
### Step 1: Define Your Function
In your `pa4_lab.py` file, write the function definition:
- Function name: `top_k_largest`
- Parameters: `lst` (a list of integers), `k` (an integer)
- Returns: a list of the top `k` largest integers in the list, sorted in descending order. You can assume that `k` is less than or equal to the length of the list.

### Step 2: Implement the Logic
To find the top `k` largest elements, you can use `sorted()` to create a new sorted list in descending order and then return the first `k` elements of that sorted list.

```python
def top_k_largest(lst, k):
    # TODO: use sorted() to create a new sorted list in descending order (Hint: use reverse=True)

    # TODO: return the first k elements of the sorted list. You can create a new list to store the top k largest elements and return that list, or you can return a slice of the sorted list directly.
```

### Step 3: Test Your Function
Test your function with the below test cases, and feel free to add more test cases to ensure your function works correctly!

```python
print(top_k_largest([3, 1, 4, 1, 5, 9], 3)) # Output: [9, 5, 4]
print(top_k_largest([10, 20, 5, 15], 2)) # Output: [20, 15]
print(top_k_largest([1, 1, 1, 1], 2)) # Output: [1, 1]
print(top_k_largest([5, 4, 3, 2, 1], 5)) # Output: [5, 4, 3, 2, 1]
```

Expected Results:
- Test 1: [9, 5, 4]
- Test 2: [20, 15]
- Test 3: [1, 1]
- Test 4: [5, 4, 3, 2, 1]

