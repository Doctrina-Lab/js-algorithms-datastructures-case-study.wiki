Let's count the _number_ of simple operations the computer has to perform!

```
function addUpTo(n) {
    return n * (n + 1) / 2;
}

// Multiplication (*) = 1
// Addition (+) = 1
// Division (/) = 1
// 3 simple operations regardless of the size of _n_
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

(Focus On a Big Picture)
```
