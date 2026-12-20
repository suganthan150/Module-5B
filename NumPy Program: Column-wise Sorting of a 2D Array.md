# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

arr = np.array([[30, 10, 20],
                [15, 40, 25],
                [50, 35, 45]])

print("Original Array:")
print(arr)

sorted_arr = np.sort(arr, axis=0)

print("Column-wise Sorted Array:")
print(sorted_arr)
```

## Output

<img width="1853" height="422" alt="Screenshot 2026-12-20 221134" src="https://github.com/user-attachments/assets/84f00064-e8ed-4a32-923d-690cfe1c0054" />


## Result
Thus, the Python program to sort the elements of each column in a 2D NumPy array in ascending order was executed successfully.
