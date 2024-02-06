# Some patterns...

* Frequency counter
* Multiple pointers
* Sliding window
* Divide and conquer
* Dynamic programming
* Greedy algorithms
* Backtracking
* **Many more!**

# Frequency counter pattern

This pattern uses objects (dictionaries) or sets to collect values/frequencies of values.

This can often avoid the need for nested loops or O(n^2) with arrays/strings.

Example: write a function called **same**, which accepts two arrays. The function should return true if every in the array has it's corresponding value squared in the second array. The frequency of values must be the same.

```
function same(arr1, arr2) {
    if (arr1.length !== arr2.length) {
        return false;
    }
    let frequencyCounter1 = {}
    let frequencyCounter2 = {}
    for (let val of arr1) {
        frequencyCounter1[val] = (frequencyCounter1[val] || 0) + 1
    }
    for (let val of arr2) {
        frequencyCounter2[val] = (frequencyCounter2[val] || 0) + 1        
    }
    for (let key in frequencyCounter1) {
        if (!(key ** 2 in frequencyCounter2)){
            return false
        }
        if (frequencyCounter2[key ** 2] !== frequencyCounter1[key]) {
            return false
        }
    }
    return true
}
```