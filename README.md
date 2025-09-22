# Largest-Number-Finder

The largestOfAll function takes a 2D array (an array of sub-arrays) and returns a new array containing the largest number from each sub-array.

How It Works

1. Create an empty array result to store the largest numbers.

2. Use an outer for loop to go through each sub-array.

3. For each sub-array, assume the first element is the maximum (let max = arr[i][0]).

4. Use an inner for loop to check every element of the sub-array.

5. If a number is greater than the current max, update max.

6. After finishing the inner loop, push the max value into the result array.

7. Return the result array after all sub-arrays are processed.
