# Racket <img src="https://img1.baidu.com/it/u=1202824151,2405246863&fm=26&fmt=auto" width = "100" height = "100" alt="Racket" align=center /> 

## Introduction
- Racket is
1. A programming language—a dialect of Lisp and a descendant of Scheme
2. A family of programming languages—variants of Racket, and more
3. A set of tools—for using a family of programming languages

- Racket’s main tools are
1. ***racket***: the core compiler, interpreter, and run-time system
2. ***DrRacket***: the programming environment
3. ***raco***: a command-line tool for executing Racket commands that install packages, build libraries, and more

### Creating Executables
1. In DrRacket, you can select the `Racket|Create Executable...` menu item
2. From a command-line prompt, `run raco exe ‹src-filename›`, where `‹src-filename›` contains the program
3. With Unix or Mac OS, you can turn the program file into an executable script by inserting the line
```racket
#! /usr/bin/env racket
```

### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

## Syntax and semantics

### Comments
#### Simple Definitions and Expressions
- A program module is written as
```racket
#lang ‹langname› ‹topform›*
```
- Where a `‹topform›` is either a `‹definition›` or an `‹expr›`

#### Definitions
- A definition of the form
```racket
( define ‹id› ‹expr› )
```
- binds `‹id›` to the result of `‹expr›`

```racket
( define ( ‹id› ‹id›* ) ‹expr›+ )
```
- binds the ***first*** `‹id›` to a function that takes arguments as named by the remaining `‹id›s`. In the function case, the `‹expr›s` are the body of the function. When the function is called, it returns the result of the last `‹expr›`
- Here is an example:
```racket
(define pie 3)             ; defines pie to be 3
 
(define (piece str)        ; defines piece as a function
  (substring str 0 pie))   ;  of one argument
 
> pie
3

> (piece "key lime")
"key"
```

#### Identifiers
- Racket’s syntax for identifiers is especially liberal. Excluding the special characters and except for the sequences of characters that make number constants, almost any sequence of non-whitespace characters forms an ‹id›
- For example `substring` is an identifier. Also, `string-append` and `a+b` are identifiers, as opposed to arithmetic expressions
- Here are several more examples
```racket
+
integer?
pass/fail
Hfuhruhurr&Uumellmahaye
john-jacob-jingleheimer-schmidt
a-b-c+1-2-3
```

### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

### Data Types

#### Boolean
- Racket has two distinguished constants to represent boolean values: `#t` for true and `#f` for false. Uppercase `#T` and `#F` are parsed as the same values, but the lowercase forms are preferred
- The `boolean?` procedure recognizes the two boolean constants. In the result of a test expression for if, cond, and, or, etc., however, any value ***other than*** `#f` counts as true
```racket
> (= 2 (+ 1 1))
#t

> (boolean? #t)
#t

> (boolean? #f)
#t

> (boolean? "no")
#f

> (if "no" 1 0)
1
```

#### Number
- A Racket number is either exact or inexact
- ***exact***
1. An arbitrarily large or small integer, such as 5, 99999999999999999
2. A rational that is exactly the ratio of two arbitrarily small or large integers, such as 1/2
3. a complex number with exact real and imaginary parts (where the imaginary part is not zero), such as 1+2i or 1/2+3/4i

- ***inexact ***
1. an IEEE floating-point representation of a number, such as 2.0 or 3.14e+87, where the IEEE infinities and not-a-number are written +inf.0, -inf.0, and +nan.0 (or -nan.0)
2. a complex number with real and imaginary parts that are IEEE floating-point representations, such as 2.0+3.0i or -inf.0+nan.0i

- Inexact numbers print with a decimal point or exponent specifier, and exact numbers print as integers and fractions
- The same conventions apply for reading number constants, but `#e` or `#i` can prefix a number to force its parsing as an exact or inexact number
- The prefixes `#b`, `#o`, and `#x` specify binary, octal, and hexadecimal interpretation of digits
```racket
> 0.5
0.5

> #e0.5
1/2

> #x03BB
955
```

- Computations that involve an inexact number produce inexact results, so that inexactness acts as a kind of taint on numbers
- Racket offers no “inexact booleans,” so computations that branch on the comparison of inexact numbers can nevertheless produce exact results
- The procedures `exact->inexact` and `inexact->exact` convert between the two types of numbers
```racket
> (/ 1 2)
1/2

> (/ 1 2.0)
0.5

> (if (= 3.0 2.999) 1 2)
2

> (inexact->exact 0.1)
3602879701896397/36028797018963968
```

- Inexact results are also produced by procedures such as sqrt, log, and sin when an exact result would require representing real numbers that are not rational
- Racket can represent only rational numbers and complex numbers with rational parts
```racket
> (sin 0)   ; rational...
0

> (sin 1/2) ; not rational...
0.479425538604203
```

#### Character
- A Racket character corresponds to a Unicode scalar value
- Roughly, a scalar value is an unsigned integer whose representation fits into 21 bits, and that maps to some notion of a natural-language character or piece of a character
- Although each Racket character corresponds to an integer, the character datatype is separate from numbers. The `char->integer` and `integer->char` procedures convert between scalar-value numbers and the corresponding character
- A printable character normally prints as `#\` followed by the represented character. An unprintable character normally prints as `#\u` followed by the scalar value as hexadecimal number
- A few characters are printed specially, for example, the space and linefeed characters print as `#\space` and `#\newline`
```racket
> (integer->char 65)
#\A

> (char->integer #\A)
65

> #\λ
#\λ

> #\u03BB
#\λ

> (integer->char 17)
#\u0011

> (char->integer #\space)
32
```

- Racket provides several classification and conversion procedures on characters. Beware, however, that conversions on some Unicode characters work as a human would expect only when they are in a string 
```racket
> (char-alphabetic? #\A)
#t

> (char-numeric? #\0)
#t

> (char-whitespace? #\newline)
#t

> (char-downcase #\A)
#\a

> (char-upcase #\ß)
#\ß
```

- The `char=?` procedure compares two or more characters
- The `char-ci=?` compares characters ignoring case
- The `eqv?` and `equal?` procedures behave the same as `char=?` on characters; use char=? when you want to more specifically declare that the values being compared are characters
```racket
> (char=? #\a #\A)
#f

> (char-ci=? #\a #\A)
#t

> (eqv? #\a #\A)
#f
```

#### Unicode Strings
- A string is a fixed-length array of `characters`
- It prints using double quotes, where double quote and backslash characters within the string are escaped with backslashes
- Other common string escapes are supported, including `\n` for a linefeed, `\r` for a carriage return, octal escapes using `\` followed by up to three octal digits, and hexadecimal escapes with `\u`(up to four digits)
```racket
> "Apple"
"Apple"

> "\u03BB"
"λ"

> (display "Apple")
Apple

> (display "a \"quoted\" thing")
a "quoted" thing

> (display "two\nlines")
two

lines

> (display "\u03BB")
λ
```

- Strings written directly as expressions are immutable, but most other strings are mutable
- The `make-string` procedure creates a mutable string given a length and optional fill character
- The `string-ref` procedure accesses a character from a string (with 0-based indexing)
- The string-set! procedure changes a character in a mutable string
```racket
> (string-ref "Apple" 0)
#\A

> (define s (make-string 5 #\.))
> s
"....."

> (string-set! s 2 #\λ)
> s
"..λ.."
```

#### Byte and Byte String
- A `byte` is an exact integer between 0 and 255
- The `byte?` predicate recognizes numbers that represent bytes
```racket
> (byte? 0)
#t

> (byte? 256)
#f
```

- A `byte string` is similar to a `string` but its content is a sequence of bytes instead of characters
- The printed form of a byte string supports such uses in particular, but prefixed with a `#`
```racket
> #"Apple"
#"Apple"

> (bytes-ref #"Apple" 0)
65

> (make-bytes 3 65)
#"AAA"

> (define b (make-bytes 2 0))
> b
#"\0\0"

> (bytes-set! b 0 1)
> (bytes-set! b 1 255)
> b
#"\1\377"
```

- The display form of a byte string writes its raw bytes to the current output port
```racket
> (display #"Apple")
Apple

> (display "\316\273")  ; same as "Î»"
Î»

> (display #"\316\273") ; UTF-8 encoding of λ
λ
```

- Racket supports three kinds of encodings directly: `UTF-8`, `Latin-1`, and the `current locale’s encoding`
- General facilities for byte-to-byte conversions fill the gap to support arbitrary string encodings
```racket
> (bytes->string/utf-8 #"\316\273")
"λ"

> (bytes->string/latin-1 #"\316\273")
"Î»"

> (parameterize ([current-locale "C"])  ; C locale supports ASCII,
    (bytes->string/locale #"\316\273")) ; only, so...
bytes->string/locale: byte string is not a valid encoding

for the current locale

  byte string: #"\316\273"

> (let ([cvt (bytes-open-converter "cp1253" ; Greek code page
                                   "UTF-8")]
        [dest (make-bytes 2)])
    (bytes-convert cvt #"\353" 0 1 dest)
    (bytes-close-converter cvt)
    (bytes->string/utf-8 dest))
"λ"
```

#### Symbol
- A `symbol` is an atomic value that prints like an identifier preceded with `'`
```racket
> 'a
'a

> (symbol? 'a)
#t
```

- Any string can be supplied to `string->symbol` to obtain the corresponding symbol
- For reader input, any character can appear directly in an identifier, except for whitespace and the following special characters
- `(` `)` `[` `]` `{` `}` `"` `,` `'` ``` `;` `#` `|` `\`
- Whitespace or special characters can be included in an identifier by quoting them with `|` or `\`
```racket
> (string->symbol "one, two")
'|one, two|

> (string->symbol "6")
'|6|
```

- The `write` function prints a symbol without a `'` prefix
```racket
> (write 'Apple)
Apple

> (display 'Apple)
Apple

> (write '|6|)
|6|

> (display '|6|)
6
```

- The `gensym` and `string->uninterned-symbol` procedures generate fresh `uninterned` symbols that are not equal to any previously interned or uninterned symbol
```racket
> (define s (gensym))
> s
'g42

> (eq? s 'g42)
#f

> (eq? 'a (string->uninterned-symbol "a"))
#f
```

#### Keyword
- A keyword value is similar to a symbol, but its printed form is prefixed with `#:`
```racket
> (string->keyword "apple")
'#:apple

> '#:apple
'#:apple

> (eq? '#:apple (string->keyword "apple"))
#t
```

- Keywords are intended for use as special markers in argument lists and in certain syntactic forms
- For run-time flags and enumerations, use symbols instead of keywords
```racket
> (define dir (find-system-path 'temp-dir)) ; not '#:temp-dir
> (with-output-to-file (build-path dir "stuff.txt")
    (lambda () (printf "example\n"))
    ; optional #:mode argument can be 'text or 'binary
    #:mode 'text
    ; optional #:exists argument can be 'replace, 'truncate, ...
    #:exists 'replace)
```

#### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

### Operators
- `*`: To compute the product of all of the input numbers
- `+`: To compute the sum of the input numbers
- `-`: Yo subtract the second (and following) number(s) from the first
- `/`: To divide the first by the second (and all following) number
- `<`: To compare real numbers for less-than
- `<=`: To compare real numbers for less-than or equality
- `=`: To compare numbers for equality
- `>`: To compare real numbers for greater-than
- `>=`: To compare real numbers for greater-than or equality

#### Reference

[Racket Operators](https://download.racket-lang.org/docs/5.0/html/htdp-langs/beginner-abbr-prim-ops.html)

### Conditional Statements

#### If statement
- This is an `if` form
```racket
(if test-expr then-expr else-expr)
```
- The first `‹test-expr›` is always evaluated. If it produces a `#f` value, then the second `‹then-expr›` is evaluated for the result of the whole if expression, otherwise the third `‹else-expr›` is evaluated for the result.
- An if form must have both a `then-expr` and an `else-expr`; the latter is ***not*** optional. To perform (or skip) side-effects based on a test-expr, use `when` or `unless`
- Here are some examples
```racket
> (if (> 2 3)
      "2 is bigger than 3"
      "2 is smaller than 3")
"2 is smaller than 3"
```

```racket
(define (reply s)
  (if (string-prefix? s "hello ")
      "hi!"
      "huh?"))
 

> (reply "hello racket")
"hi!"

> (reply "λx:(μα.α→α).xx")
"huh?"
```

- Complex conditionals can be formed by nesting `if` expressions
```racket
(define (reply-non-string s)
  (if (string? s)
      (if (string-prefix? s "hello ")
          "hi!"
          "huh?")
      "huh?"))
```

##### `when`
- This is an `when` form
```racket
(when test-expr body ...+)
```
- Evaluates `test-expr`. If the result is `#f`, then the result of the when expression is `#<void>`. Otherwise, the bodys are evaluated, and the last body is in tail position with respect to the when form
- Here is a example
```racket
> (when (positive? -5)
    (display "hi"))
> (when (positive? 5)
    (display "hi")
    (display " there"))
hi there
```

##### `unless`
- This is an `unless` form
```racket
(unless test-expr body ...+)
```
- Equivalent to (when (not test-expr) body ...+)
```racket
> (unless (positive? 5)
    (display "hi"))
> (unless (positive? -5)
    (display "hi")
    (display " there"))
hi there
```

#### `and` and `or`
- Racket provides more readable shortcuts through the `and` and `or` forms
```racket
( and ‹expr›* )
( or ‹expr›* )
```
- The `and` form short-circuits: it stops and returns `#f` when an expression produces `#f`, otherwise it keeps going
- The `or` form produces `#f` if all of its `exprs` produce `#f`. Otherwise, it produces the first `#f` value from its `exprs`. As a special case, (or) produces #f

- Here is an example for `and`
```racket
(define (reply-only-enthusiastic s)
  (if (and (string? s)
           (string-prefix? s "hello ")
           (string-suffix? s "!"))
      "hi!"
      "huh?"))
 
> (reply-only-enthusiastic "hello racket!")
"hi!"

> (reply-only-enthusiastic "hello racket")
"huh?"
```

- Here is an example for `or`
```racket
> (define (got-milk? lst)
    (and (not (null? lst))
         (or (eq? 'milk (car lst))
             (got-milk? (cdr lst))))) ; recurs only if needed
> (got-milk? '(apple banana))
#f

> (got-milk? '(apple milk banana))
#t
```

#### `cond`
- The `cond` form chains a series of tests to select a result expression
- The syntax of `cond` is as follows
```racket
(cond [test-expr body ...+]
      ...)
```
- Each `test-expr` is evaluated in order. If it produces `#f`, the corresponding `bodys` are ignored, and evaluation proceeds to the next `test-expr`. As soon as a `test-expr` produces a `#t` value, the associated `bodys` are evaluated to produce the result for the `cond` form, and ***no*** further `test-exprs` are evaluated

- The last `test-expr` in a `cond` can be replaced by `else`. In terms of evaluation, `else` serves as a synonym for `#t`, but it clarifies that the last clause is meant to catch all remaining cases. If `else` is not used, then it is possible that no `test-exprs` produce a `#t` value; in that case, the result of the `cond` expression is `#<void>`.

- Here is an example:
```racket
(define (reply-more s)
  (cond
   [(string-prefix? s "hello ")
    "hi!"]
   [(string-prefix? s "goodbye ")
    "bye!"]
   [(string-suffix? s "?")
    "I don't know"]
   [else "huh?"]))
 

> (reply-more "hello racket")
"hi!"

> (reply-more "goodbye cruel world")
"bye!"

> (reply-more "what is your favorite color?")
"I don't know"

> (reply-more "mine is lime green")
"huh?"
```

- The use of square brackets for `cond` clauses is a convention. In Racket, parentheses and square brackets are actually interchangeable, as long as `(` is matched with `)` and `[` is matched with `]`

##### The full syntax of `cond`
- The full syntax of cond includes two more kinds of clauses
```racket
(cond cond-clause ...)
 
cond-clause = [test-expr then-body ...+]
 	 	| [else then-body ...+]
 	 	| [test-expr => proc-expr]
 	 	| [test-expr]
```
- The `=>` variant captures the true result of its `test-expr` and passes it to the result of the `proc-expr`, which must be a function of one argument
```racket
> (define (after-groucho lst)
    (cond
      [(member "Groucho" lst) => cdr]
      [else (error "not there")]))
> (after-groucho '("Harpo" "Groucho" "Zeppo"))
'("Zeppo")

> (after-groucho '("Harpo" "Zeppo"))
not there
```

#### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

### Functions
#### Function calls
- Function calls are called procedure applications in more traditional terminology
- The syntax of a function call is
```racket
(proc-expr arg-expr ...)
```
- When `proc-expr` is not an identifier that is bound as a syntax transformer
- Here are some examples:
1. `string-append`: append strings
```racket
> (string-append "rope" "twine" "yarn")
"ropetwineyarn"
```

2. `substring`: extract a substring
```racket
> (substring "corduroys" 0 4)
"cord"
```

3. `string-prefix`: recognize string prefix/suffix
```racket
> (string-prefix? "shoelace" "shoe")
#t

> (string-suffix? "shoelace" "shoe")
#f
```

4. `string`: recognize strings
```racket
> (string? "Ceci n'est pas une string.")
#t

> (string? 1)
#f
```

5. `sqrt`: find a square root
```racket
> (sqrt 16)
4

> (sqrt -16)
0+4i
```

6. `+`: add numbers
```racket
> (+ 1 2)
3
```

7. `-`: subtract numbers
```racket
> (- 2 1)
1
```

8. `<`: compare numbers
```racket
> (< 2 1)
#f

> (>= 2 1)
#t
```

9. `number`: recognize numbers
```racket
> (number? "c'est une number")
#f

> (number? 1)
#t
```

10. `equal`: compare anything
```racket
> (equal? 6 "half dozen")
#f

> (equal? 6 6)
#t

> (equal? "half dozen" "half dozen")
#t
```

#### Evaluation Order and Arity
- A function call is evaluated by first evaluating the `proc-expr` and all `arg-exprs` in order (left to right). Then, if `proc-expr` produces a function that accepts ***as many arguments as*** supplied `arg-exprs`, the function is called. Otherwise, an exception is raised
```racket
> (cons 1 null)
'(1)

> (+ 1 2 3)
6

> (cons 1 2 3)
;cons: arity mismatch, 
;the expected number of arguments does not match the given
;number
;  expected: 2
;  given: 3

> (1 2 3)
;application: not a procedure,
;expected a procedure that can be applied to arguments
;  given: 1
```

-Some functions, such as `cons`, accept a fixed number of arguments. Some functions, such as `+` or `list`, accept any number of arguments. Some functions accept a range of argument counts, for example `substring` accepts either two or three arguments. A function’s `arity` is the number of arguments that it accepts

#### Keyword Arguments
- Some functions accept keyword arguments in addition to by-position arguments
```racket
(proc-expr arg ...)
arg = arg-expr
    | arg-keyword arg-expr
```

- For example:
```racket
(go "super.rkt" #:mode 'fast)
```

#### The apply Function
- The syntax for function calls supports any number of arguments, but a specific call always specifies a fixed number of arguments. As a result, a function that takes a list of arguments cannot directly apply a function like `+` to all of the items in a list
- The `apply` function offers a way around this restriction. It takes a function and a list argument, and it applies the function to the values in the list
```racket
(define (avg lst)
  (/ (apply + lst) (length lst)))
 
> (avg '(1 2 3))
2

> (avg '(1 2))
3/2

> (avg '(1 2 3 4))
5/2
```

- As a convenience, the apply function accepts additional arguments between the function and the list. The additional arguments are effectively consed onto the argument list
```racket
(define (anti-sum lst)
  (apply - 0 lst))
 
> (anti-sum '(1 2 3))
-6
```

- The apply function accepts keyword arguments, too, and it passes them along to the called function
```racket
(apply go #:mode 'fast '("super.rkt"))
(apply go '("super.rkt") #:mode 'fast)
```

### Function: lambda
- A lambda expression creates a function
- A lambda expression has the form
```racket
(lambda (arg-id ...)
  body ...+)
```
- A lambda form with n `arg-ids` accepts n argument

#### Declaring a Rest Argument
- A `lambda` expression can also have the form
```racket
(lambda rest-id
  body ...+)
```
- a `lambda` expression can have a single `rest-id` that is not surrounded by parentheses. The resulting function accepts any number of arguments, and the arguments are put into a list bound to `rest-id`
```racket
> ((lambda x x)
   1 2 3)
'(1 2 3)

> ((lambda x x))
'()

> ((lambda x (car x))
   1 2 3)
1
```
- Functions with a `rest-id` often use `apply` to call another function that accepts any number of arguments
```racket
(define max-mag
  (lambda nums
    (apply max (map magnitude nums))))
 
> (max 1 -2 0)
1

> (max-mag 1 -2 0)
2
```

- The lambda form also supports required arguments combined with a `rest-id`
```racket
(lambda (arg-id ...+ . rest-id)
  body ...+)
```
- The result of this form is a function that requires at least as many arguments as `arg-ids`, and also accepts any number of additional arguments
- A `rest-id` variable is sometimes called a `rest argument`, because it accepts the `rest` of the function arguments
```racket
(define max-mag
  (lambda (num . nums)
    (apply max (map magnitude (cons num nums)))))
 
> (max-mag 1 -2 0)
2

> (max-mag)
;max-mag: arity mismatch;
;the expected number of arguments does not match the given
;number
;  expected: at least 1
;  given: 0
```

#### Declaring Optional Arguments
- Instead of just an identifier, an argument (other than a rest argument) in a lambda form can be specified with an identifier and a default value
```racket
(lambda gen-formals
  body ...+)
 
  gen-formals = (arg ...)
              | rest-id
              | (arg ...+ . rest-id)
 	 	 	 	 
    arg = arg-id
              | [arg-id default-expr]
```
- An argument of the form `[arg-id default-expr]` is ***optional***. When the argument is not supplied in an application, `default-expr` produces the default value. The `default-expr` can refer to any preceding `arg-id`, and every following `arg-id` must have a default as well
```racket
(define greet
  (lambda (given [surname "Smith"])
    (string-append "Hello, " given " " surname)))
 
> (greet "John")
"Hello, John Smith"

> (greet "John" "Doe")
"Hello, John Doe"

(define greet
  (lambda (given [surname (if (equal? given "John")
                              "Doe"
                              "Smith")])
    (string-append "Hello, " given " " surname)))
 

> (greet "John")
"Hello, John Doe"

> (greet "Adam")
"Hello, Adam Smith"
```

#### Declaring Keyword Arguments
- A `lambda` form can declare an argument to be passed by keyword, instead of position. Keyword arguments can be mixed with by-position arguments, and default-value expressions can be supplied for either kind of argument
```racket
(lambda gen-formals
  body ...+)
 
  gen-formals = (arg ...)
              | rest-id
              | (arg ...+ . rest-id)
 	 	 	 	 
    arg = arg-id
              | [arg-id default-expr]
              | arg-keyword arg-id
              | arg-keyword [arg-id default-expr]
```
- An argument specified as arg-keyword `arg-id` is supplied by an application using the same `arg-keyword`. The position of the keyword–identifier pair in the argument list does not matter for matching with arguments in an application, because it will be matched to an argument value by keyword instead of by position
```racket
(define greet
  (lambda (given #:last surname)
    (string-append "Hello, " given " " surname)))
 

> (greet "John" #:last "Smith")
"Hello, John Smith"

> (greet #:last "Doe" "John")
"Hello, John Doe"
```

- An arg-keyword `[arg-id default-expr]` argument specifies a keyword-based argument with a default value
```racket
(define greet
  (lambda (#:hi [hi "Hello"] given #:last [surname "Smith"])
    (string-append hi ", " given " " surname)))
 
> (greet "John")
"Hello, John Smith"

> (greet "Karl" #:last "Marx")
"Hello, Karl Marx"

> (greet "John" #:hi "Howdy")
"Howdy, John Smith"

> (greet "Karl" #:last "Marx" #:hi "Guten Tag")
"Guten Tag, Karl Marx"
```

#### Arity-Sensitive Functions: case-lambda
- The `case-lambda` form creates a function that can have completely different behaviors depending on the number of arguments that are supplied. A case-lambda expression has the form
```racket
(case-lambda
  [formals body ...+]
  ...)
 
  formals = (arg-id ...)
 	  | rest-id
 	   | (arg-id ...+ . rest-id)
```
- where each `[formals body ...+]` is analogous to (`lambda` formals body ...+). Applying a function produced by `case-lambda` is like applying a lambda for the first case that matches the number of given arguments
```racket
(define greet
  (case-lambda
    [(name) (string-append "Hello, " name)]
    [(given surname) (string-append "Hello, " given " " surname)]))
 
> (greet "John")
"Hello, John"

> (greet "John" "Smith")
"Hello, John Smith"

> (greet)
;greet: arity mismatch;
; the expected number of arguments does not match the given
;number
;  given: 0
```

#### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

### Classes
- A class expression denotes a first-class value, just like a lambda expression
```racket
(class superclass-expr decl-or-expr ...)
```
- The `superclass-expr` determines the superclass for the new class
- Each `decl-or-expr` is either a declaration related to methods, fields, and initialization arguments, or it is an expression that is evaluated each time that the class is instantiated
- By convention, class names end with `%`
```racket
(class object%
  (init size)                ; initialization argument
 
  (define current-size size) ; field
 
  (super-new)                ; superclass initialization
 
  (define/public (get-size)
    current-size)
 
  (define/public (grow amt)
    (set! current-size (+ amt current-size)))
 
  (define/public (eat other-fish)
    (grow (send other-fish get-size))))
```

- The size initialization argument must be supplied via a named argument when instantiating the class through the `new` form
```racket
(new (class object% (init size) ....) [size 10])
```

#### Interfaces

<img src="https://math.hws.edu/javanotes/c5/multiple-inheritance.png" width = "500" height = "500" alt="Interfaces" align=center /> 


- Interfaces are useful for checking that an object or a class implements a set of methods with a particular behavior
- This use of interfaces is helpful even without a static type system
- An interface in Racket is created using the `interface` form
```racket
(interface (superinterface-expr ...) id ...)
```

- To declare that a class implements an interface, the `class*` form must be used instead of `class`
```racket
(class* superclass-expr (interface-expr ...) decl-or-expr ...)
```

#### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

## Data Structures and Libraries

### Data Structer

#### Pairs and Lists
- A pair joins two arbitrary values
- Pairs are immutable
- The `cons` procedure constructs pairs
- The `car` and `cdr` procedures extract the first and second elements of the pair
```racket
> (cons 1 2)
'(1 . 2)

> (cons (cons 1 2) 3)
'((1 . 2) . 3)

> (car (cons 1 2))
1

> (cdr (cons 1 2))
2

> (pair? (cons 1 2))
#t
```

- A list is a combination of pairs that creates a linked list
- More precisely, a list is either the empty list `null`, or it is a pair whose first element is a list element and whose second element is a list
- The `list?` predicate recognizes lists
- The `null?` predicate recognizes the empty list
```racket
> null
'()

> (cons 0 (cons 1 (cons 2 null)))
'(0 1 2)

> (list? null)
#t

> (list? (cons 1 (cons 2 null)))
#t

> (list? (cons 1 2))
#f
```

- The `write` and `display` functions print a pair or list without a leading `'`, `cons`, `list`, or `list*`
- There is no difference between `write` and `display` for a pair or list, except as they apply to elements of the list
```racket
> (write (cons 1 2))
(1 . 2)

> (display (cons 1 2))
(1 . 2)

> (write null)
()

> (display null)
()

> (write (list 1 2 "3"))
(1 2 "3")

> (display (list 1 2 "3"))
(1 2 3)
```

- Among the most important predefined procedures on lists are those that iterate through the list’s elements
```racket
> (map (lambda (i) (/ 1 i))
       '(1 2 3))
'(1 1/2 1/3)

> (andmap (lambda (i) (i . < . 3))
         '(1 2 3))
#f

> (ormap (lambda (i) (i . < . 3))
         '(1 2 3))
#t

> (filter (lambda (i) (i . < . 3))
          '(1 2 3))
'(1 2)

> (foldl (lambda (v i) (+ v i))
         10
         '(1 2 3))
16

> (for-each (lambda (i) (display i))
            '(1 2 3))
123

> (member "Keys"
          '("Florida" "Keys" "U.S.A."))
'("Keys" "U.S.A.")

> (assoc 'where
         '((when "3:30") (where "Florida") (who "Mickey")))
'(where "Florida")
```

#### Vectors
- A vector is a fixed-length array of arbitrary values
- Like strings, a vector is either mutable or immutable, and vectors written directly as expressions are immutable
- Vector supports constant-time access and update of its elements
- A vector prints similar to a list but a vector is prefixed with `#` after `'`, or it uses `vector` if one of its elements cannot be expressed with quote
- For a vector as an expression, an optional length can be supplied
- Also, a vector as an expression implicitly quotes the forms for its content, which means that identifiers and parenthesized forms in a vector constant represent symbols and lists
```racket
> #("a" "b" "c")
'#("a" "b" "c")

> #(name (that tune))
'#(name (that tune))

> #4(baldwin bruce)
'#(baldwin bruce bruce bruce)

> (vector-ref #("a" "b" "c") 1)
"b"

> (vector-ref #(name (that tune)) 1)
'(that tune)
```

- Vectors can be converted to lists and vice versa via `vector->list` and `list->vector`
```racket
> (list->vector (map string-titlecase
                     (vector->list #("three" "blind" "mice"))))
'#("Three" "Blind" "Mice")
```

#### Hash Tables

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d0/Hash_table_5_0_1_1_1_1_1_LL.svg/450px-Hash_table_5_0_1_1_1_1_1_LL.svg.png" width = "500" height = "800" alt="Interfaces" align=center /> 

- A hash table implements a mapping from keys to values, where both keys and values can be arbitrary Racket values, and access and update to the table are normally constant-time operations
- Keys are compared using `equal?`, `eqv?`, or `eq?`, depending on whether the hash table is created with `make-hash`, `make-hasheqv`, or `make-hasheq`
```racket
> (define ht (make-hash))
> (hash-set! ht "apple" '(red round))
> (hash-set! ht "banana" '(yellow long))
> (hash-ref ht "apple")
'(red round)

> (hash-ref ht "coconut")
hash-ref: no value found for key

  key: "coconut"

> (hash-ref ht "coconut" "not there")
"not there"
```

- The `hash`, `hasheqv`, and `hasheq` functions create immutable hash tables from an initial set of keys and values
- Immutable hash tables can be extended with `hash-set`
```racket
> (define ht (hash "apple" 'red "banana" 'yellow))
> (hash-ref ht "apple")
'red

> (define ht2 (hash-set ht "coconut" 'brown))
> (hash-ref ht "coconut")
hash-ref: no value found for key

  key: "coconut"

> (hash-ref ht2 "coconut")
'brown
```

- A literal immutable hash table can be written as an expression by using `#hash` (for an `equal?`-based table), `#hasheqv` (for an `eqv?`-based table), or `#hasheq` (for an `eq?`-based table)
```racket
> (define ht #hash(("apple" . red)
                   ("banana" . yellow)))
> (hash-ref ht "apple")
'red
```

- Both mutable and immutable hash tables print like immutable hash tables
```racket
> #hash(("apple" . red)
        ("banana" . yellow))
'#hash(("apple" . red) ("banana" . yellow))

> (hash 1 (srcloc "file.rkt" 1 0 1 (+ 4 4)))
(hash 1 (srcloc "file.rkt" 1 0 1 8))
```

#### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

### Library
- Each Racket module typically resides in its own file
```racket
#lang racket
 
(provide print-cake)
 
; draws a cake with n candles
(define (print-cake n)
  (show "   ~a   " n #\.)
  (show " .-~a-. " n #\|)
  (show " | ~a | " n #\space)
  (show "---~a---" n #\-))
 
(define (show fmt n ch)
  (printf fmt (make-string n ch))
  (newline))
```

- Then, other modules can import `"cake.rkt"` to use the `print-cake` function
```racket
#lang racket
 
(require "cake.rkt")
 
(print-cake (random 30))
```

- The relative reference `"cake.rkt"` in the import `(require "cake.rkt")` works if the `"cake.rkt"` and `"random-cake.rkt"` modules are in the same directory

#### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

## Supported Paradigms
1. Functional programming: Functional programming is in many respects a simpler and more clean programming paradigm than the imperative one. The reason is that the paradigm originates from a purely mathematical discipline

2. Procedural programming: Procedural programming is a programming paradigm built around the idea that programs are sequences of instructions to be executed

3. Modular programming: A module interface expresses the elements that are provided and required by the module. The elements defined in the interface are detectable by other modules. The implementation contains the working code that corresponds to the elements declared in the interface

4. Object-oriented programming: The object-oriented paradigm has gained great popularity in the recent decade. The primary and most direct reason is undoubtedly the strong support of encapsulation and the logical grouping of program aspects. These properties are very important when programs become larger and larger

5. Logic programming: The logic paradigm is dramatically different from the other three main programming paradigms. The logic paradigm fits extremely well when applied in problem domains that deal with the extraction of knowledge from basic facts and relations. The logical paradigm seems less natural in the more general areas of computation

6. Reflective programming: Reflective programming is a mechanism that lets a process introspective capabilities. The reflection APIs built into programming languages allow you to inspect code at runtime. You can use this ability to learn about the surrounding codebase and its contents

7. Meta programming: Metaprogramming is a programming technique in which computer programs have the ability to treat other programs as their data. It means that a program can be designed to read, generate, analyze or transform other programs, and even modify itself while running

8. Literate programming: Literate programming is a programming paradigm introduced by Donald Knuth in which a computer program is given an explanation of its logic in a natural language, such as English, interspersed with snippets of macros and traditional source code, from which compilable source code can be generated

### Reference

[Wiki](https://en.wikipedia.org/wiki/Programming_paradigm#Support_for_multiple_paradigms)

[Detail of Support Paradigms](http://people.cs.aau.dk/~normark/prog3-03/html/notes/paradigms_themes-paradigm-overview-section.html)

[Quora](https://www.quora.com/Can-one-programming-language-have-all-the-paradigms-Is-there-anyway-to-put-more-and-more-paradigms-into-one-programming-language)

## Under the Hood

### Compilation 
- Lisp is a wide family of language and implementations
- Dynamic in the context of Lisp means that the code has a certain flexibility at runtime. It can be changed or replaced for example. This is not the same as dynamically typed
- Often Lisp implementations have a compiler available at runtime
- When this compiler is incremental, it does not need whole programs, but can compile single Lisp forms. Then we say that the compiler supports incremental compilation
- Note that most Lisp compilers are not `Just In Tim` compilers
- Additionally most Lisp systems with both a compiler and an interpreter allow the execution of interpreted and compiled code to be freely mixed

### Runtime lookup
- This runtime lookup in combination with an incremental compiler allows us to generate Lisp code, compile it, load it into the current Lisp system and have it modify the Lisp program piece by piece
- This is done by using an indirection

### Reference

[Under the Hood](https://stackoverflow.com/questions/12593768/how-is-lisp-dynamic-and-compiled/12595700#12595700)

### macros
- Lisp programs are lists of atoms
- Where an atom is some indivisible unit of syntax, like a literal value or a variable name (“symbol”). A complex Lisp program is made up of many lists nested inside each other. Here’s a function definition, for example
- A pattern-based macro replaces any code that matches a pattern to an expansion that uses parts of the original syntax that match parts of the pattern

### Reference
[Racket Guide](https://docs.racket-lang.org/guide/index.html)

## The advantage and disadvantage of Racket
### Racket embodied nine new ideas
1. Conditionals: A conditional is an if-then-else construct
2. A function type: In Racket, functions are first class objects-- they're a data type just like integers, strings, etc, and have a literal representation, can be stored in variables, can be passed as arguments, and so on
3. Recursion: Recursion existed as a mathematical concept before Lisp of course, but Racket was the first programming language to support it
4. A new concept of variables: In Racket, all variables are effectively pointers
5. Garbage-collection
6. Programs composed of expressions: Racket programs are trees of expressions, each of which returns a value
7. A symbol type: Symbols differ from strings in that you can test equality by comparing a pointer
8. A notation for code using trees of symbols
9. The whole language always available: There is no real distinction between read-time, compile-time, and runtime

### The disadvantage of Racket
1. High difficulty: Racket's macros have repeatedly made me desperate, and it feels more difficult than C++ template metaprogramming
2. Less use: A search will find that there are very few companies using Racket and very few job opportunities
3. Many dialects: Racket has its own strengths and difficult choices
4. Implementation Miscellaneous: When Racket is selected, there are more than a dozen open source and commercial implementations to be selected
5. Editor unfamiliar: For the open source Racket implementation, Emacs is currently the only option, but I hate the heavy use of the Ctrl key in Emacs

### Reference
[Advantage](http://www.paulgraham.com/diff.html)

[Disadvantage](https://blog.csdn.net/weixin_39767322/article/details/110816378?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_utm_term~default-9.no_search_link&spm=1001.2101.3001.4242.6)