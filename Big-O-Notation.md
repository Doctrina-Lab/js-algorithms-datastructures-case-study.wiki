## _"Focus On a Big Picture"_

_**Big O Notation** allows to talk formally about how the runtime of an algorithm grows as the input grow._

## Time Complexity

### How can we analyze the runtime of an algorithm as the size of the inputs increases?

Let's count the _number_ of simple operations the computer has to perform!

```
function addUpTo(n) {
    return n * (n + 1) / 2;
}

// Multiplication (*) = 1
// Addition (+) = 1
// Division (/) = 1
// 3 simple operations regardless of the size of _n_

// COMPLEXITY = O(1)
```

```
function addUpTo(n) {
    let total = 0;
    for (let i = 0; i <= n; i++) {
        total += i;
    }
    return total;
}

// Assignment (let total = 0;) = 1
// Assignment (let i = 0;) = 1
// Comparison (<=) = n;
// Addition and assignment (i++) = n
// Addition and assignment (+=) = n

// COMPLEXITY = O(n)
```

A few more examples:

```
function addUpAndDown(n) {
    console.log("Going up!");
    for (let i = 0; i <= n; i++) {
        console.log(i);
    }
    console.log("At the top!\nGoing down...");
    for (let i = n; i >= 0; i--) {
        console.log(i);
    }
    console.log("Back down. Bye!");
}

// COMPLEXITY = O(n)
```

```
function printAllPairs(n) {
    let pairCount = 0;
    for (let i = 0; i < n; i++) {
        for (let j = 0; j < n; j++) {
            console.log(i, j);
            pairCount++;
        }
    }
    console.log(pairCount);
}

// COMPLEXITY = O(n^2)
```

## (Auxiliary) Space Complexity

### How much additional memory do we need to allocate in order to run the code in our algorithm?

* most primitives are constant space
* String require _O(n)_ space (where _n_ is the string length)

```
function sum(arr) {
    let total = 0;
    for (let i = 0; i < arr.length; i++) {
        total += arr[i];
    }
    return total;
}

// let total = 0; - one number
// let i = 0; - another number 
// COMPLEXITY = O(1) space!
```

```
function double(arr) {
    let newArr = [];
    for (let i = 0; i < arr.length; i++) {
        newArr.push(2 * arr[i]);
    }
    return newArr;
}

// newArr growth as arr growth!
// COMPLEXITY = O(n) space!
```

## Logarithms

### Logarithmic time complexity O(log n) is great!

It's just slightly bigger than O(1).

### Who cares?

Certain searching algorithms have logarithmic time complexity.

Efficient sorting algorithms involve logarithms.

Recursion sometimes involves logarithmic space complexity.
