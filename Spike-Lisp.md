Spike-Lisp is a dialect of the [Lisp Programming Language](https://en.wikipedia.org/wiki/Lisp_(programming_language)) that runs directly from within Spike! It's based on [Little Lisp](https://github.com/maryrosecook/littlelisp).

Lisp is a functional language. There are no variables. Everything is a function call. To learn a bit more about the basic syntax of Lisp, take a look at [this article about Little Lisp](https://maryrosecook.com/blog/post/little-lisp-interpreter) and the [Lisp Wikipedia Page](https://en.wikipedia.org/wiki/Lisp_(programming_language)#Syntax_and_semantics).

## Message Format

To properly run Spike Lisp code, run commands with the following format, noting the newlines as well. Replace `{bt}` with the backtick character.

```
$exec
{bt}{bt}{bt}lisp
(code)
{bt}{bt}{bt}
```

## Available Functions

Function | Description | Example
--- | --- | --- 
head(array)|returns the first element of an array|(head (1 2 3 4)) ;;returns 1;;
--- | --- | --- 
tail(array)|returns all but the first element of an array|(tail (1 2 3 4)) ;;returns (2 3 4);;
--- | --- | --- 
print(input)|prints the value of the input|(print (1 2 3 4)) ;;prints [1, 2, 3, 4]
--- | --- | --- 
add(array)|returns the sum of all values in the array|(add (1 2 3 4)) ;;returns 10;;
--- | --- | --- 
sub(array)|returns the difference of all values in the array|(sub (7 4)) ;;returns 3;;
--- | --- | --- 
