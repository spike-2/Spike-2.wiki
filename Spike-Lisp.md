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

Function|Description|Example
---|---|---