### _"Focus On a Big Picture"_

_**Big O Notation** allows to talk formally about how the runtime of an algorithm grows as the input grow._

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