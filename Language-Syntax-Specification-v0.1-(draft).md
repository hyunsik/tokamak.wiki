## Declaring Constants and Variables
*Constant*
```
let y = 1;
let point1 = (0.4, 0.7); // tuple
let point1 = Point {x: 0.4, y: 0.7}; // struct
```

*Variable*
```
var x = 1;
var point1 = (0.4, 0.7); // tuple
var point2 = Point {x: 0.4, y: 0.7}; // struct
```

*With type annotation*
```
var x: i32 = 1;
let y: f32 = 1.0;
// tuple type
let point1: (f64, f64) = (0.4, 0.7);

// struct type
struct Point {x: f64, y: f64}; 
let point2: Point = Point {x: 0.4, 0.7};
```

# Data Types

## Primitive Types
|type|description|alias|
|----|-----------|-----|
|bool|...........|.....|
|i8  |...........|.....|
|i16 |...........|.....|
|i32 |...........|int (32bit machine)|
|i64 |...........|int (64bit machine)|
|f32 |...........|float|
|f64 |...........|double|

## Collection Types

*Struct*
```
struct Point { x: f64, y: f64 };
let p1 = Point {x: 0.5, y: 0.7};
```

*Tuple*
```
let point: (f64, f64) = (1.9, 8.0);
```

# Functions
## Defining Functions

*Without return value*
```
fn hello(x: i32) {
  println("Hello!")
}
```
*With a single return value*
```
fn pass(x: i32) : i32 { x }
```

*With a single return value*
```
fn pass(x: i32, y: i64) : (i32, i64) { (x, y) }
```

## Closure
```
let lambda = |x,z| -> x + z;
assert_eq(3, lamda(1,2));
```
## Calling Functions
```
let x = pass(1, 2)
```

# Package and Module
A package is a hierarchical collection of modules. It is a single unit of code distribution. A package can be a library, a executable program, or both.

A module is a collection of multiple functions and types. A single source file corresponds to a module. So, all functions and types in a single source file belong to a single module. Modules can form a hierarchical structure like a tree. Some module can have one or more sub modules. A module can be imported by another module with  ``import`` keyword.

```
import std::sql::math::sin;        // import a single function
import std::sql::math::{cos, tan}; // import multiple functions
import std::sql::math::*;          // import all functions and types which belong to std::sql::math.
```