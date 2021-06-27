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
head(array) | returns the first element of an array | (head (1 2 3 4)) ;;returns 1;;
tail(array) | returns all but the first element of an array | (tail (1 2 3 4)) ;;returns (2 3 4);;
print(input) | prints the value of the input | (print (1 2 3 4)) ;;prints (1, 2, 3, 4)
add(array) | returns the sum of all values in the array | (add (1 2 3 4)) ;;returns 10;;
sub(array) | returns the difference of all values in the array | (sub (7 4)) ;;returns 3;;
mult(array) | returns the product of all values in the array | (mult (1 2 3 4)) ;;returns 24;;
div(array) | returns the quotient of all values in the array | (div (56 8)) ;;returns 7;;
push(value (array)) | pushes a value onto the end of an array | (push (4 (1 2 3))) ;;returns (1 2 3 4);;
get(index (array)) | returns the value in an array at a given index | (get (2 (1 2 3 4 5))) ;;returns 3;;
length(array) | returns the length of a given array | (length (1 2 3 4) ;;returns 4;;
eval(input) | evaluates an expression as a Spike command | (eval ("$wallet @user")) ;;will run $wallet on @user;;