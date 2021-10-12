Slisp is a dialect of the [Lisp Programming Language](https://en.wikipedia.org/wiki/Lisp_(programming_language)) that runs directly from within Spike! This specific dialect is a decedent of [eLispsis](https://github.com/jwMaxwell/eLispsis), which is a minimal Lisp dialect build on NodeJS.

Lisp is a functional language. There are no variables. Everything is a function call. To learn a bit more about the basic syntax of Lisp, take a look at the [Lisp Wikipedia Page](https://en.wikipedia.org/wiki/Lisp_(programming_language)#Syntax_and_semantics).

## Message Format

To properly run Spike Lisp code, run commands with the following format, noting the newlines as well.
````
$slisp
```lisp
(code)
```
````
## Available Operators
Operator | Description | Example
--- | --- | ---
`+` | Adds all elements within a list | `(+ 1 2 3)` => `6`
`-` | Subtracts all elements in a list, left to right | `(- 10 4 2)` => `4`
`*` | Multiplies all elements in a list | `(* 2 3 4)` => `24`
`/` | Divides all elements in a list, left to right | `(/ 144 12 3)` => `4`
`%` | Modulo all elements in a list, left to right | `(% 15 20 3)` => 0`

## Available Functions

Function | Description | Example
--- | --- | --- 
`atom` | Returns `t` if the given value is an atom | `(atom 'hi)` => `t`
`quote` | returns a literal value rather than the evaluated value | `(quote (atom 'hi))` => `(atom 'hi)`
`car` | Get first element of list. | `(car '(1 2 3 4))` => `1`
`cdr` | Get list without first element. | `(cdr '(1 2 3 4))` => `(2 3 4)`
`eq` | Returns true if the two values are equal | `(eq 'g 'r)` => `()`
`cons` | Pushes an element to the front of a list | `(cons 'a '(b c d e))` => `(a b c d e)`

`print` | Print input | `(print '(1 2 3 4))`


## Definitions / Declarations
Name | Description | Example
--- | --- | ---
`let` | Define a variable or multiple variables | `( let( ($a1 (0 0 0)) ($a2 (1 2 3)) ($a3 (2 4 6)) ))`
`define` | Define a function | `(define( sum (x y) (add x y) ) (sum(2 4)) )`
`lamdba` | Define a lambda (anonymous) function | `((lambda (x) (rest x)) ("a" "b" "c"))`
`if` | Create an "if" statement | `(if 0 (print (1 2 3)) (print (4 5 6) )` => `5, 6`

## Mounting / Calling Programs
If you would like to save your program, you can use the `$mount` command followed by the name of you program and the code. 
````
$mount example
```lisp
(print ("This is an example"))
```
````

To run a program that you or someone else has previously saved, you can use the `$call` command followed by the name of the program and any required parameters.
```
$call example
```

## Adding Parameters to Programs
If you plan to save your code but would like to have some user input (for example, a string to print out), you will need to use program parameters. The names of the parameters variables are $0, $1, $2, etc. If your code contains a variable with the same name as a program parameter, it will be overwritten.
````
$mount example
```lisp
(print (add ($0 $1)))
```
````
To add parameters to program calls, you simply append them to the end of the `$call` command (comma separated).
```
$call example 5 7
```
## Example programs
### Hello, world!
This is everyone's first program and it should be yours too.
```
(print ("Hello, world!"))
```

### FizzBuzz
The goal of FizzBuzz is to a program that prints each number from 1 to 100. For each multiple of 3, print "Fizz" instead of the number. For each multiple of 5, print "Buzz" instead of the number. For numbers which are multiples of both 3 and 5, print "FizzBuzz" instead of the number.
```
(
  define( fb (num) 
  (
    if (eq ((mod (num 3)) (mod (num 5)) 0)) 
      (head ("FizzBuzz")) 
      (if (eq ((mod (num 3)) 0))
        (head ("Fizz"))
        (if (eq ((mod(num 5)) 0))
          (head ("Buzz"))
          (head (add (head (num) "")))
        )
      )
  ))
  
  (
    define ( loop (x) 
      (if (gt (push (20 (cp x)))) 
        ((fb (x)) (loop ((add (push (1 x))))))
        (fb (x))
      )
    ) 
    (loop (1)) 
  )
)
```