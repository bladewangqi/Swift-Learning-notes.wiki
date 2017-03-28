## Structs
### In Swift prefer using Structs, since
* Performance, structs are much better than objects, since structs are using stack which is faster than heap used by objects.
* Mutability, structs are safer especially with multiple-thread case. Immutable means no unexpectable results.
### isUniquelyReferencedNonObjC function
Swift function **isUniquelyReferencedNonObjC**, which checks whether an instance of a class is uniquely referenced. But just working for Swift classes.
### Exceptions which structs are stored on heap
Swift structs are commonly stored on the stack rather than on the heap. However, there are exceptions. If a struct has a dynamic size, or if a struct is too large, it will be stored on the heap. Also, if a struct value is closed over by a function (like in the examples using closure), the value is stored on the heap so that it persists, even when the scope it’s defined in will exit.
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