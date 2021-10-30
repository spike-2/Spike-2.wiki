**Spike-Lisp has been deprecated, and is to be replaced with [Slisp](https://github.com/jwMaxwell/Spike-2/wiki/Slisp/). No new bug reports will be accepted for Spike-Lisp, and it will be removed without notice.**

***

Spike-Lisp is a dialect of the [Lisp Programming Language](https://en.wikipedia.org/wiki/Lisp_(programming_language)) that runs directly from within Spike! It's based on [Little Lisp](https://github.com/maryrosecook/littlelisp).

Lisp is a functional language. There are no variables. Everything is a function call. To learn a bit more about the basic syntax of Lisp, take a look at [this article about Little Lisp](https://maryrosecook.com/blog/post/little-lisp-interpreter) and the [Lisp Wikipedia Page](https://en.wikipedia.org/wiki/Lisp_(programming_language)#Syntax_and_semantics).

## Message Format

To properly run Spike Lisp code, run commands with the following format, noting the newlines as well.
````
$exec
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
`%` | Modulo |
`\|` | |
`&` | |
`>` | |
`<` | |
`>=` | |
`<=` | |
`=` | |
`~` | |

## Available Functions

Function | Description | Example
--- | --- | --- 
`head` | Get first element of list. | `(head (1 2 3 4))` => `1`
`tail` | Get list without first element. | `(tail (1 2 3 4))` => `(2 3 4)`
`print` | Print input. Not strictly necessary as Spike-Lisp runs as a REPL. | `(print (1 2 3 4))`
`sort` | Sort a list | `(sort (5 3 2 4 1))` => `(1 2 3 4 5)`
`push` | Push value to end of list. | `(push (4 (1 2 3)))` => `(1 2 3 4)`
`get` | Get value at given index of list. | `(get (2 (1 2 3 4 5)))` => `3`
`cp` | Copy a given array | `(cp (1 2 3 4))` => `(1 2 3 4)`
`length` | Get length of list. | `(length (1 2 3 4)` => `4`
`eval` | Evaluate an expression as a Spike command. Some commands, like premium or gambling commands, are unavailable in Spike-Lisp. | `(eval ("$embedify hello; world"))` will create an embed with the title "hello" and the body "world"
`;;comment;;` | A comment. | `;; this is a comment ;;`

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