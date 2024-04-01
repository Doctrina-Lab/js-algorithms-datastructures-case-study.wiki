## How recursive functions work

Invoke the **same** function with different input until you reach your base case.

## Base Case

The condition when the recursion ends.
**This is the most important concept to understand.**

## Two essential parts of a recursive function

* Base Case
* Different Input

## Helper Method Recursion

```
function outer(input){
    
    var outerScopedVariable = []

    function helper(helperInput){
        // modify the outerScopedVariable
        helper(helperInput--)
    }
    
    helper(input)

    return outerScopedVariable;

}
```