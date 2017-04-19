## Structs
### In Swift prefer using Structs, since
* Performance, structs are much better than objects, since structs are using stack which is faster than heap used by objects.
* Mutability, structs are safer especially with multiple-thread case. Immutable means no unexpectable results.
### isUniquelyReferencedNonObjC function
Swift function **isUniquelyReferencedNonObjC**, which checks whether an instance of a class is uniquely referenced. But just working for Swift classes.
### Exceptions which structs are stored on heap
Swift structs are commonly stored on the stack rather than on the heap. However, there are exceptions. If a struct has a dynamic size, or if a struct is too large, it will be stored on the heap. Also, if a struct value is closed over by a function (like in the examples using closure), the value is stored on the heap so that it persists, even when the scope it’s defined in will exit.
## Functions
### Functions can be assigned to variables and passed in and out of other functions as arguments.
```javascript
// This is a function that takes an Int and prints it. 
func printInt(i: Int) { 
    print("you passed \(i)") 
}
// This assigns the function you just declared to a variable. 
// Note the absence of () after the function name. 
let funVar = printInt
// Now you can call that function using your variable. Note the use of () after the 
// variable name. 
funVar(2) 
// will print out "you passed 2"
// You can also write a function that takes a function as an argument. 
func useFunction(funParam: (Int) -> () ) { 
    // call the passed-in function:
    funParam(3) 
}
// You can call this new function passing in either the original function: 
useFunction(printInt)
// or the variable: 
useFunction(funVar)

/////////////////////////////////////////////////

// This is a function that returns another function. 
// The returned function takes an Int and returns a String. 
func returnFunc() -> (Int) -> String { 
    func innerFunc(i: Int) -> String { 
        return "you passed \(i) to the returned function" 
    } 
    return innerFunc
} 
let myFunc = returnFunc() 
myFunc(3) 
// print you passed 3 to the returned function
```
### Functions can “capture” variables that exist outside of their local scope.
When a function references variables outside the function’s scope, those variables are “captured” and stick around after they would otherwise fall out of scope and be destroyed.
```javascript
func returnFunc() -> (Int) -> () { 
    var counter = 0 // local variable declaration
    func innerFunc(i: Int) { 
        counter += i // counter is "captured" 
        print("running total is now \(counter)") 
    }
    return innerFunc
    // Normally counter, being a local variable, would go out of scope 
    // here and be destroyed. But instead, it will be kept alive for 
    // use by innerFunc.
}
let f = returnFunc()
f(3) // will print "running total is now 3" 
f(4) // will print "running total is now 7"
// If we call returnFunc() again, a fresh counter variable will be 
// created and captured.
let g = returnFunc() 
g(2) // will print "running total is now 2" 
g(2) // will print "running total is now 4"
// This does not affect our first function, which still has its own 
// captured version of counter.
f(2) // will print "running total is now 9"
```
### Functions can be declared using the { } syntax for closure expressions.
In Swift, you can declare functions in two ways. One is with the func keyword. The other way is to use a "closure expression". Functions declared as closure expressions can be thought of as function “literals”.
```javascript
func doubler(i: Int) -> Int { return i * 2 } 
// The following runs doubler on each number, returning a new array of the results.
let a = [1, 2, 3, 4].map(doubler) 
// `a` now contains [2, 4, 6, 8].
let doubler = { (i: Int) -> Int in return i*2 } 
// doubler can be used just the same way as before
[1, 2, 3].map(doubler)
```
## Memory
### weak vs. unowned
* A weak variable always needs to be defined using var and optional types.
* unowned variable can be defined using let and be immutable.
## New Keywords
### inout
If you want a function to modify a parameter’s value, and you want those changes to persist after the function call has ended, define that parameter as an in-out parameter instead. You write an in-out parameter by placing the inout keyword right before a parameter’s type. An in-out parameter has a value that is passed in to the function, is modified by the function, and is passed back out of the function to replace the original value.
```javascript
func swapTwoInts(_ a: inout Int, _ b: inout Int) {
    let temporaryA = a
    a = b
    b = temporaryA
}

var someInt = 3
var anotherInt = 107
swapTwoInts(&someInt, &anotherInt)
print("someInt is now \(someInt), and anotherInt is now \(anotherInt)")
// Prints "someInt is now 107, and anotherInt is now 3"
```
### mutating
Structures and enumerations are value types. By default, the properties of a value type cannot be modified from within its instance methods. 
However, if you need to modify the properties of your structure or enumeration within a particular method, you can opt in to mutating behavior for that method. The method can then mutate (that is, change) its properties from within the method, and any changes that it makes are written back to the original structure when the method ends. The method can also assign a completely new instance to its implicit self property, and this new instance will replace the existing one when the method ends.
```javascript
struct Point {
    var x = 0.0, y = 0.0
    mutating func moveBy(x deltaX: Double, y deltaY: Double) {
        x += deltaX
        y += deltaY
    }
}
var somePoint = Point(x: 1.0, y: 1.0)
somePoint.moveBy(x: 2.0, y: 3.0)
print("The point is now at (\(somePoint.x), \(somePoint.y))")
// Prints "The point is now at (3.0, 4.0)"

struct Point {
    var x = 0.0, y = 0.0
    mutating func moveBy(x deltaX: Double, y deltaY: Double) {
        self = Point(x: x + deltaX, y: y + deltaY)
    }
}
```