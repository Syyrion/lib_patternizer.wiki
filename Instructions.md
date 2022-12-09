**Patternizer v0.20**

- [Math](#math)
- [Stack Operations](#stack-operations)
- [Boolean Operators](#boolean-operators)
  - [Comparison](#comparison)
  - [Logical](#logical)
- [Control flow](#control-flow)
- [Global Variables](#global-variables)
- [Functions](#functions)
  - [Positioning](#positioning)
  - [Thickness](#thickness)
  - [Timeline](#timeline)
- [Other](#other)

# Math

For non-communative operations, the operation is performed on the second popped number using the first (`a b -` is `a - b`).

* `0 1 2 3`  
  Any number by itself pushes that number to the stack. Floating point numbers are also accepted.

* `+`  
  Pops two numbers, adds them, and pushes the result.

* `-`  
  Pops two numbers, subtracts them, and pushes the result.

* `*`  
  Pops two numbers, multiplies them, and pushes the result.

* `/`  
  Pops two numbers, divides them, and pushes the result.

* `%`  
  Pops two numbers, takes the modulus of them, and pushes the result.

* `floor`  
  Pops a number and pushes the floor of that number.

* `ceil`  
  Pops a number and pushes the ceiling of that number.

* `abs`  
  Pops a number and pushes the absolute value of that number.

* `rnd`  
  Pops two numbers and picks a random integer within their range. Both inputs must be integers. The number popped first is the upper bound and the second is the lower bound.

# Stack Operations

Before and after snapshots of the stack are shown as `( <before> -- <after> )`

* `dup`  
  Duplicates the top value of the stack.  
  `( a -- a a )`

* `drop`  
  Deletes the top value of the stack.  
  `( a -- )`

* `swap`  
  Swaps the top two values of the stack.  
  `( a b -- b a )`

* `over`  
  Duplicates the value under the value on top of the stack.  
  `( a b -- a b a )`

* `roll`  
  Pops two numbers: The first value popped is the number of times to roll the stack and the second is the depth. A negative depth value will start indexing from the bottom of the stack. A negative roll value will roll the stack in the opposite direction. If either argument is 0, nothing happens.  
  `( a b c d 4 1 -- b c d a )`  
  `( a b c d 3 1 -- a c d b )`  
  `( a b c d 3 -1 -- a d b c )`  
  `( a b c d -1 1 -- b c d a )`

# Boolean Operators

Boolean operators push 1 if true, 0 if false. Any number that is not 0 is true.

## Comparison

* `==`  
  Equality.

* `!=`  
  Inequality.

* `>`  
  Greater than.

* `>=`  
  Greater than or equal to.

* `<`  
  Less than.

* `<=`  
  Less than or equal to.

## Logical

* `or`  
  Logical or.

* `and`  
  Logical and.

* `not`  
  Logical not.
  

# Control flow

* `while <body> end`  
  Pops a value. If it's false, skip to the instruction after `end`, otherwise run body. When the statements are done, pop another value and perform a check and repeat as described.

* `for <body> end`  
  Duplicates and pops a value. If it is false, drop the value on top of the stack and jump to the instruction after `end`. If it's true, decrement the value by 1 and push it back to the stack and enter the loop. When the body is done, duplicate and pop another value and repeat as described.

* `if <body> end`  
  Pops a value. If it's true, the body is run.

* `if <body1> else <body2> end`  
  Pops a value. If it's true, `<body1>` is run, otherwise `<body2>` is run.

* `return`  
  Stops the program. The stack is the output.

# Global Variables

* `$sides`  
  Pushes the side count. Constant after initialization. Initialized to `Patternizer.sides:get()`. The default is the current side count.

* `$hsides`  
  Pushes `$sides` divided by 2 (unrounded).

* `$th`  
  Pushes `THICKNESS` to the stack.

* `$idealth`  
  Pushes the ideal thickness to the stack. Constant after initialization. Depends on the speed and difficulty multipliers.

* `$idealdl`  
  Pushes the ideal delay to the stack. Constant after initialization. Depends on the speed and difficulty multipliers.

* `$sperpr`  
  Pushes the seconds per player rotation (constant).

* `$abs`  
  Pushes the absolute pivot to the stack. Initialized to a random side [0, `$sides`).

* `$rel`  
  Pushes the relative pivot to the stack. Initialized to 0. Ranges from [0, `$sides`).

* `$rof`  
  Pushes the relative offset to the stack. Initialized to 0. Ranges from [-`$hsides`, `$hsides`)

* `$mirror`  
  Pushes the mirror value to the stack. Initialized to 1 or -1.

* `$tolerance`  
  Pushes the tolerance to the stack. Initialized to `Patternizer.tolerance:get()`. The default is 4.

# Functions

## Positioning

* `a`  
  Pushes the absolute position. (Identical to `$abs`.)  

* `r`  
  Pushes the true relative position.  

* `>>`  
  Used to shift a pivot location that has been pushed to the stack. Pops two values. The first is the amount to shift and the second is the pivot. Pushes the shifted pivot. Acts in the clockwise direction.

* `<<`  
  Same as above but acts anticlockwise.

* `rmv`  
  Pops the top value of the stack and moves the relative pivot (`$rel`) by that amount. Also updates the relative offset (`$rof`) with the signed rotational side distance between the new position and old position. (This is not necessarily equal to the argument passed to `rmv`.)

* `amv`  
  Pops the the stack and moves the relative pivot (`$rel`) to the absolute position (`$abs`) shifted clockwise by the value popped. The relative offset is still updated as usual.

## Thickness

* `i`  
  Converts units of ideal thickness to absolute thickness.  

* `spath`  
  Pushes the short path thickness. Derived from the relative offset (`$rof`).  
  
* `lpath`  
  Pushes the long path thickness. Derived from the relative offset (`$rof`).  

* `th2s`  
  Converts an absolute thickness value to seconds.
  
* `s2th`  
  Converts a seconds value to absolute thickness.

## Timeline

* `h:<pattern>`  
  Pops the top two numbers on the stack. The first number is the position; the second is the absolute thickness. Adds a wall creation event to the timeline.

* `t:<pattern>`  
  Same as above but adds the tolerance value to the thickness.
  
* `p:<pattern>`  
  Same as above but also delays the timeline by the amount of time it takes for the wall to travel its full thickness. (This delay ignores the tolerance value.) Generally the default choice for generating patterns.

* `sleep`  
  Accepts a duration in seconds and adds a wait event to the timeline.

* `thsleep`  
  Accepts a thickness and waits the coresponding amount of seconds.  

* `rsleep`  
  Waits the amount of time it would take for the player to rotate a certain number of revolutions.

* `call:<char>`  
  Creates a function event for the first character after the colon. First, a number is popped to indicate how many arguments the function should recieve. Then that many numbers are popped and saved for later use with the function call. Arguments are passed to the function in the reverse order in which they were popped i.e. the first popped number is the last argument of the called function and vice versa.

# Other

* `#restrict`  
  A preprocessor flag that separates the main body of code and a restrict expression. This is used by Patternizer's pattern spawner to decide whether a pattern should or should not be spawned. See more in [Stackup](Stackup) and [Patternizer](Patternizer).