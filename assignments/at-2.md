### 1. Reversing

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]])
arr2 = arr[::-1]
print(arr2)

```

**Output**

```
[[4 5 6]
 [1 2 3]]
```

`::-1` made `arr` be assigned in reverse.

### 2. Descending Order
```python
import numpy as np

# Create a NumPy array
arr = np.array([3, 1, 2, 4])


sorted_arr = np.sort(arr)[::-1]

print("Original array:", arr)
print("Sorted array (DESC order):", sorted_arr)

```


**Output**
```
Original array: [3 1 2 4]
Sorted array (ascending order): [4 3 2 1]

```


---
### 3. Find Output
1. 
```
day1    420
day2    380
day3    390
dtype: int64
```
2. 
```
day1    420
day2    380
dtype: int64
``` 
3. 
```
   calories  duration
0       420        50
1       380        40
2       390        45
```
4. 
![[Pasted image 20251110223240.png]]

5. 

![[Pasted image 20251110223644.png]]


6. 
![[Pasted image 20251110223816.png]]