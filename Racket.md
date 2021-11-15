# Racket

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

### Values

### Data Types

#### Boolean

#### Number

#### Character

#### Unicode Strings

#### Byte and Byte String

#### Symbol

#### Keyword

### Operators

### Conditional Statements

### Functions

### Objects, Arrays, and Classes

### Anonymous Functions

## Data Structures and Libraries

### Data Structer

### Library

### Asynchronous Programming

## Supported Paradigms

## Under the Hood

## The advantage and disadvantage of Racket