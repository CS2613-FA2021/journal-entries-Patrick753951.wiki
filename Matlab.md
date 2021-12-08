# Matlab <img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Matlab_Logo.png" width = "100" height = "100" alt="Matlab" align=center /> 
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

#### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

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

#### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

### Data Type
- MATLAB provides 15 fundamental data types
- Every data type stores data that is in the form of a matrix or array
- The size of this matrix or array is a minimum of 0-by-0 and this can grow up to a matrix or array of any size

1. `int8`: 8-bit signed integer
2. `uint8`: 8-bit unsigned integer
3. `int16`: 16-bit signed integer
4. `uint16`: 16-bit unsigned integer
5. `int32`: 32-bit signed integer
6. `uint32`: 32-bit unsigned integer
7. `int64`: 64-bit signed integer
8. `uint64`: 64-bit unsigned integer
9. `single`: single precision numerical data
10. `double`: double precision numerical data
11. `logical`: logical values of 1 or 0, represent true and false respectively
12. `char`: character data (strings are stored as vector of characters)
13. `cell array`: array of indexed cells, each capable of storing an array of a different dimension and data type
14. `structure`: C-like structures, each structure having named fields capable of storing an array of a different dimension and data type
15. `function handle`: pointer to a function
16. `user classes`: objects constructed from a user-defined class
17. `java classes`: objects constructed from a Java class

#### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

### Conditional Statements

#### If...end statement

<img src="https://static.javatpoint.com/tutorial/matlab/images/matlab-if-else-end-statement.png" width = "500" height = "500" alt="Matlab" align=center />

- The syntax of the if statement
```matlab
if <expression>
% statement(s) will execute if the boolean expression is true 
<statements>
end
```
- If the calculation result of the expression is "true", then in the code block, the if statement will be executed
- If the calculation result of the expression is "false", then the statement after the end of the first set of code will be executed

```matlab
a = 10;
% check the condition using if statement 
   if a < 20 
   % if condition is true then print the following 
       fprintf('a is less than 20' );
   end
fprintf('value of a is : %d
', a);

a is less than 20
value of a is : 10
```

#### if...else...end statement
- The syntax of the if...else...end statement
```matlab
if <expression>
% statement(s) will execute if the boolean expression is true 
<statement(s)>
else
<statement(s)>
% statement(s) will execute if the boolean expression is false 
end
```

- If the value of the Boolean expression is "true", then the code block of if will be executed
- If the value of the Boolean expression is "false", the code block of else will be executed
```matlab
a = 100;
% check the boolean condition 
   if a <20 
        % if condition is true then print the following 
       fprintf('a is less than 20');
   else
       % if condition is false then print the following 
       fprintf('a is not less than 20');
   end
   fprintf('value of a is: %d', a);

a is not less than 20
value of a is: 100
```

#### if...elseif...elseif...else...end statement

<img src="https://i1.wp.com/www.electroniclinic.com/wp-content/uploads/2021/05/else-if-flow-chart.jpg?ssl=1" width = "800" height = "500" alt="Matlab" align=center />

- The syntax for if...elseif...elseif...else...end statement
```matlab
if <expression 1>
% Executes when the expression 1 is true 
<statement(s)>
elseif <expression 2>
% Executes when the boolean expression 2 is true
<statement(s)>
Elseif <expression 3>
% Executes when the boolean expression 3 is true 
<statement(s)>
else 
% executes when the none of the above condition is true 
<statement(s)>
end
```

- ***Important Notes***
1. An if can have zero or more else, but it must follow the elseif (that is, there will be an else only if the elseif exists)
2. An if can have zero or more elseifs, and else must appear
3. Once the elseif matches successfully, the remaining elseif will not be tested

```matlab
a = 100; 
%check the boolean condition 
   if a == 10 
         % if condition is true then print the following 
       fprintf('Value of a is 10'); 
    elseif( a == 20) 
       % if else if condition is true 
       fprintf( 'Value of a is 20'); 
    elseif a == 30 
        % if else if condition is true   
       fprintf('Value of a is 30' ); 
   else 
        % if none of the conditions is true ' 
       fprintf('None of the values ​​are matching'); 
   fprintf('Exact value of a is: %d', a ); 
   end
```

#### switch statement

<img src="https://electricalworkbook.com/wp-content/uploads/2018/08/switch1.png" width = "300" height = "500" alt="Matlab" align=center />

- The switch block in MATLAB conditionally executes a set of statements. These statements are executed from several options, each of which covers a case statement
- ***Important Notes***
1. Calculation switch_expression is a scalar or string
2. Calculation case_expression is a string or cell array of scalar, scalar or string

- The cases where case is true are as follows
1. For numbers, eq(case_expression,switch_expression)
2. For strings, strcmp(case_expression,switch_expression)
3. For objects, the eq function is supported, eq(case_expression,switch_expression)
4. For the cell array case_expression, at least one of the elements that match the switch_expression in the cell array, such as numbers, strings, and objects as defined above

- The syntax for switch statement
```matlab
switch <switch_expression> 
   case <case_expression> 
     <statements> 
   case <case_expression> 
     <statements> 
     ... 
     ... 
   otherwise 
       <statements> 
end
```

- Here is an example:
```matlab
grade ='B'; 
   switch(grade) 
   case'A' 
      fprintf('Excellent! 
'); 
   case'B' 
       fprintf('Well done 
' ); 
   case'C' 
      fprintf('Well done 
'); 
   case'D' 
      fprintf('You passed 
'); 
   
   case'F' 
     fprintf('Better try again 
' ); 
     
   otherwise 
     fprintf('Invalid grade 
'); 
   end
```

#### while loop
- MATLAB's while loop will repeatedly execute the expression between the while and end statements, as long as the expression is true
- The syntax for while loop
```matlab
while <expression>
   <statements>
end
```

- Here is an example:
```matlab
a = 10;
% while loop execution 
while( a <20)
  fprintf('value of a: %d\n', a);
  a = a + 1;
end
```

#### For loop
- The for loop in MATLAB is a repetitive control structure, which can effectively write a loop, but the number of executions is specific
- The syntax for for loop
```matlab
for index = values
  <program statements>
          ...
end
```

- The value of the for loop has one of the following three forms
1. `initval:endval`: Increase the index variable by 1 from the initial to the final value, and repeat the program statement until the index value is greater than the final value
2. `initval:step:endval`: The index is incremented by the value step in each iteration, or decremented when the step is negative
3. `valArray`: Create a column vector index in the subsequent columns of each iteration of the valArrayon array

- Here is an example:
```matlab
for a = 10:20 
  fprintf('value of a: %d 
', a); 
end
```

#### break statement
- The break statement in MATLAB is used to terminate the execution of a for or while loop
```matlab
a = 10; 
% while loop execution 
 while (a <20) 
      fprintf('value of a: %d 
', a); 
      a = a+1; 
      if( a> 15) 
         % terminate the loop using break statement 
          break; 
      end 
  end
```

#### continue statement
- The continue statement in MATLAB controls to skip certain statements in the loop body
```matlab
a = 10;
%while loop execution 
while a <20
  if a == 15
      % skip the iteration 
      a = a + 1;
      continue;
  end
  fprintf('value of a: %d
', a);
  a = a + 1;     
end
```

#### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

### Functions
- A function is a group of statements that together perform a task
- In MATLAB, functions are defined in separate files
- The first line of a function starts with the keyword function, it gives the name of the function and order of arguments
```matlab
function max = mymax(n1, n2, n3, n4, n5)

%This function calculates the maximum of the
% five numbers given as input
max =  n1;
if(n2 > max)
   max = n2;
end
if(n3 > max)
   max = n3;
end
if(n4 > max)
   max = n4;
end
if(n5 > max)
   max = n5;
end
```

#### Anonymous Functions
- It consists of a single MATLAB expression and any number of input and output arguments
- You can define an anonymous function right at the MATLAB command line or within a function or script
```matlab
power = @(x, n) x.^n;
result1 = power(7, 3)
result2 = power(49, 0.5)
result3 = power(10, -10)
result4 = power (4.5, 1.5)
```

#### Global Variables
- Global variables can be shared by more than one function
- If you want to access that variable from the base workspace, then declare the variable at the command line
```matlab
function avg = average(nums)
global TOTAL
avg = sum(nums)/TOTAL;
end
```

#### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

## Data Structures and Libraries

### Data Structer

#### Vectors
- A vector is a one-dimensional array of numbers
- MATLAB allows creating two types of vectors
1. Row vectors
2. Column vectors

##### Row Vectors
- Row vectors are created by enclosing the set of elements in square brackets, using ***space*** or ***comma*** to delimit the elements
```matlab
r = [7 8 9 10 11]
```

##### Column Vectors
- Column vectors are created by enclosing the set of elements in square brackets, using ***semicolon*** to delimit the elements
```matlab
c = [7;  8;  9;  10; 11]
```

##### Referencing the Elements of a Vector
- You can reference one or more of the elements of a vector in several ways. The ith component of a vector v is referred as v(i)
```matlab
v = [ 1; 2; 3; 4; 5; 6];	% creating a column vector of 6 elements
v(3)

ans = 3
```

- When you reference a vector with a colon, such as v(:), all the components of the vector are listed
```matlab
v = [ 1; 2; 3; 4; 5; 6];	% creating a column vector of 6 elements
v(:)

ans =
     1
     2
     3
     4
     5
     6
```

- MATLAB allows you to select a range of elements from a vector
```matlab
rv = [1 2 3 4 5 6 7 8 9];
sub_rv = rv(3:7)

sub_rv =

   3   4   5   6   7
```

##### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

#### Matrix
- A matrix is a two-dimensional array of numbers
- In MATLAB, you create a matrix by entering elements in each row as comma or space delimited numbers and using semicolons to mark the end of each row
```matlab
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8]

a =
      1     2     3     4     5
      2     3     4     5     6
      3     4     5     6     7
      4     5     6     7     8
```

##### Referencing the Elements
- To reference an element in the m row and n column
```matlab
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8];
a(2,5)

ans =  6
```

- To reference all the elements in the m column
```matlab
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8];
v = a(:,4)

v =
      4
      5
      6
      7
```

- You can also select the elements in the mth through nth columns
```matlab
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8];
a(:, 2:3)

ans =
      2     3
      3     4
      4     5
      5     6
```

##### Deleting a Row or a Column in a Matrix
- You can delete an entire row or column of a matrix by assigning an empty set of square braces [] to that row or column
```matlab
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8];
a( 4 , : ) = []

a =
      1     2     3     4     5
      2     3     4     5     6
      3     4     5     6     7
```

```matlab
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8];
a(: , 5)=[]

a =
      1     2     3     4
      2     3     4     5
      3     4     5     6
      4     5     6     7
```

##### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

#### Arrays
- All variables of all data types in MATLAB are multidimensional arrays
- A vector is a one-dimensional array and a matrix is a two-dimensional array

##### Special Arrays
1. `zeros()`: The zeros() function creates an array of all zeros
```matlab
zeros(5)

ans =
      0     0     0     0     0
      0     0     0     0     0
      0     0     0     0     0
      0     0     0     0     0
      0     0     0     0     0
```

2. `ones()`: The ones() function creates an array of all ones
```matlab
ones(4,3)

ans =
      1     1     1
      1     1     1
      1     1     1
      1     1     1
```

3. `eye()`: The eye() function creates an identity matrix
```matlab
eye(4)

ans =
      1     0     0     0
      0     1     0     0
      0     0     1     0
      0     0     0     1
```

4. `rand()`: The rand() function creates an array of uniformly distributed random numbers on (0,1)
```matlab
rand(3, 5)

ans =
   0.8147    0.9134    0.2785    0.9649    0.9572
   0.9058    0.6324    0.5469    0.1576    0.4854
   0.1270    0.0975    0.9575    0.9706    0.8003
```

5. `magic()`:
- A magic square is a square that produces the same sum, when its elements are added row-wise, column-wise or diagonally
- The magic() function creates a magic square array
- It takes a singular argument that gives the size of the square
- The argument must be a scalar greater than or equal to 3
```matlab
magic(4)

ans =
   16     2     3    13
   5    11    10     8
   9     7     6    12
   4    14    15     1
```

##### Cell Array
- Cell arrays are arrays of indexed cells where each cell can store an array of a different dimensions and data types
- The `cell` function is used for creating a cell array
- The syntax for the cell function is
```matlab
C = cell(dim)
C = cell(dim1,...,dimN)
D = cell(obj)
```

- Here is an example:
```matlab
c = cell(2, 5);
c = {'Red', 'Blue', 'Green', 'Yellow', 'White'; 1 2 3 4 5}

c = 
{
   [1,1] = Red
   [2,1] =  1
   [1,2] = Blue
   [2,2] =  2
   [1,3] = Green
   [2,3] =  3
   [1,4] = Yellow
   [2,4] =  4
   [1,5] = White
   [2,5] =  5
}
```

###### Accessing Data in Cell Arrays
- There are two ways to refer to the elements of a cell array
1. Enclosing the indices in first bracket (), to refer to sets of cells
```matlab
c = {'Red', 'Blue', 'Green', 'Yellow', 'White'; 1 2 3 4 5};
c(1:2,1:2)

ans = 
{
   [1,1] = Red
   [2,1] =  1
   [1,2] = Blue
   [2,2] =  2
}
```

2. Enclosing the indices in braces {}, to refer to the data within individual cells
```matlab
c = {'Red', 'Blue', 'Green', 'Yellow', 'White'; 1 2 3 4 5};
c{1, 2:4}

ans = Blue
ans = Green
ans = Yellow
```

##### Reference
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_overview.htm)

[MathWorks](https://www.mathworks.com/help/matlab/index.html)

## Supported Paradigms

### Object-Oriented Programming
- Object-oriented programming is a design approach that enables you to programmatically define structures called objects that combine data (properties) together with functions that operate on that data (methods)

### Functional Programming
- functional programming is a programming paradigm where programs are constructed by applying and composing functions
- It is a declarative programming paradigm in which function definitions are trees of expressions that map values to other values, rather than a sequence of imperative statements which update the running state of the program

### Imperative programming
- Imperative programming (from Latin imperare = command) is the oldest programming paradigm. A program based on this paradigm is made up of a clearly-defined sequence of instructions to a computer

### Procedural Programming
- Procedural programming is a programming paradigm built around the idea that programs are sequences of instructions to be executed
- They focus heavily on splitting up programs into named sets of instructions called procedures, analogous to functions

### Interpreted Programming
- Interpreters run through a program line by line and execute each command
- Here, if the author decides he wants to use a different kind of olive oil, he could scratch the old one out and add the new one

### Reference
[Object-oriented](https://www.sas.upenn.edu/~jesusfv/Lecture_HPC_7_Programming_Paradigms.pdf)

[Functional](https://www.sas.upenn.edu/~jesusfv/Lecture_HPC_7_Programming_Paradigms.pdf)

[Imperative programming](https://www.ionos.ca/digitalguide/websites/web-development/imperative-programming/)

[Procedural Programming](https://deepsource.io/glossary/procedural-programming/)

[Interpreted Programming](https://www.freecodecamp.org/news/compiled-versus-interpreted-languages/)
 
## Under the Hood
- Matlab stores all matrices as long vectors
- When you ask for specific entries, it converts the (row,column) notation to a vector index and grabs that
- That's why it's so easy to change the dimensions of vectors, as we'll see below
- It's also the reason that we can extract values from a matrix two ways: using subscripts (row,column) and linear indices
```matlab
A(1), A(2), A(3), A(4)

ans =

     1

ans =

     2

ans =

     5

ans =

    18
```

- Matlab stores entries in what's called "column major" order
- That is, when numbering indices, it goes down the first column, then the second column, then the third, etc., continuing to count
- This is why we need to know the size of a matrix before we can convert subscripts to indices
- What's important about all of this is that we can treat any matrix in Matlab as a vector (one index) or an array (multiple indices), depending on which is more convenient

### Reference
[Under the hood](https://people.duke.edu/~jmp33/matlab/basic_syntax.html#24)