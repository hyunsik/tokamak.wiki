## Declaring Constants and Variables
*Variable*
```
var x = 1;
```

*Constant*
```
let y = 1;
```

*With type annotation*
```
var x: i32 = 1;
let y: f32 = 1.0;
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
struct Point { x: f64, y: f64 }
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
```
## Calling Functions
```
let x = pass(1, 2)
```