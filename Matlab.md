# Matlab
- MATLAB is a fourth-generation high-level programming language and interactive environment for numerical computation, visualization and programming
- Uses of MATLAB
1. Signal Processing and Communications
2. Image and Video Processing
3. Control Systems
4. Test and Measurement
5. Computational Finance
6. Computational Biology

## Syntax and semantics
- MATLAB is an interpreted environment. In other words, you give a command and MATLAB executes it right away

### Comments

#### Use of Semicolon(;)
- Semicolon (;) indicates end of statement. However, if you want to suppress and hide the MATLAB output for an expression, add a semicolon after the expression
```matlab
x = 3;
y = x + 5
```

#### Adding Comments
- The percent symbol (%) is used for indicating a comment line
```matlab
x = 9	     % assign the value 9 to x
```

#### Special Variables and Constants
1. `ans`: Most recent answer
2. `eps`: Accuracy of floating-point precision
3. `i,j`: The imaginary unit √-1
4. `Inf`: Infinity
5. `NaN`: Undefined numerical result (not a number)
6. `pi`: The number π

### Variables
- In MATLAB, every variable is an array or matrix

#### Naming Variables
- Variable names consist of a letter followed by any number of letters, digits or underscore
- MATLAB is ***case-sensitive***
- Variable names can be of any length, however, MATLAB uses only first N characters, where N is given by the function ***namelengthmax***

### Important notes
1. Once a variable is entered into the system, you can refer to it later
2. Variables must have values before they are used
3. When an expression returns a result that is not assigned to any variable, the system assigns it to a variable named ans, which can be used later
```matlab
sqrt(78);
9876/ans

ans =  1118.2
```

#### Multiple Assignments
- You can have multiple assignments on the same line
```matlab
a = 2; b = 7; c = a * b
```

#### `Who`
- The `who` command displays all the variable names you have used
- The whos command displays little more about the variables
1. Variables currently in memory
2. Type of each variables
3. Memory allocated to each variable
4. Whether they are complex variables or not

#### `Clear`
- The clear command deletes all variable from the memory
```matlab
clear x     % it will delete x, won't display anything
clear       % it will delete all variables in the workspace
            %  peacefully and unobtrusively 
```

#### Long Assignments
- Long assignments can be extended to another line by using an ellipses (...)
```matlab
initial_velocity = 0;
acceleration = 9.8;
time = 20;
final_velocity = initial_velocity ...
    + acceleration * time
```

#### The format Command
- By default, MATLAB displays numbers with ***four*** decimal place values. This is known as ***short format***
```matlab
format short
x = 7 + 10/3 + 5 ^ 1.2
x = 17.232
```

- The `format long` command displays 16 digits after decimal
```matlab
format long
x = 7 + 10/3 + 5 ^ 1.2
x = 17.2319816406394
```

- The `format bank` command rounds numbers to two decimal places
```matlab
format bank
daily_wage = 177.45;
weekly_wage = daily_wage * 6
weekly_wage = 1064.70
```

- The `format short e` command allows displaying in exponential form with four decimal places plus the exponent
```matlab
format short e
4.678 * 4.9
ans = 2.2922e+01
```

- The `format long e` command allows displaying in exponential form with 16 decimal places plus the exponent
```matlab
format long e
x = pi
x = 3.141592653589793e+00
```

- The `format rat` command gives the closest rational expression resulting from a calculation
```matlab
format rat
4.678 * 4.9
ans = 34177/1491 
```

### Operators
#### Arithmetic Operators 
1. `+`: Addition or unary plus. A+B adds the values stored in variables A and B
2. `-`: Subtraction or unary minus. A-B subtracts the value of B from A
3. `-`: Matrix multiplication. C = A*B is the linear algebraic product of the matrices A and B
4. `.*`: Array multiplication. A.*B is the element-by-element product of the arrays A and B. A and B must have the same size, unless one of them is a scalar
5. `/`: Slash or matrix right division. B/A is roughly the same as B*inv(A). More precisely, B/A = (A'\B')'
6. `./`: Array right division. A./B is the matrix with elements A(i,j)/B(i,j). A and B must have the same size, unless one of them is a scalar
7. `\`: Backslash or matrix left division
8. `.\`: Array left division. A.\B is the matrix with elements B(i,j)/A(i,j). A and B must have the same size, unless one of them is a scalar
9. `^`: Matrix power. X^p is X to the power p
10. `.^`: Array power. A.^B is the matrix with elements A(i,j) to the B(i,j) power
11. `'`: Matrix transpose. A' is the linear algebraic transpose of A
12. `.'`: Array transpose. A.' is the array transpose of A

#### Relational Operators 
1. `<`: Less than
2. `<=`: Less than or equal to
3. `>`: Greater than
4. `>=`: Greater than or equal to
5. `==`: Equal to
6. `~=`: Not equal to

### Data Type
- MATLAB provides 15 fundamental data types
- Every data type stores data that is in the form of a matrix or array
- The size of this matrix or array is a minimum of 0-by-0 and this can grow up to a matrix or array of any size

### Conditional Statements

### Functions

## Data Structures and Libraries

### Data Structer

### Library

## Supported Paradigms
 
## Under the Hood