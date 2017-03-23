## Structs
### In Swift prefer using Structs, since
* Performance, structs are much better than objects, since structs are using stack which is faster than heap used by objects.
* Mutability, structs are safer especially with multiple-thread case. Immutable means no unexpectable results.

### isUniquelyReferencedNonObjC function
Swift function **isUniquelyReferencedNonObjC**, which checks whether an instance of a class is uniquely referenced. But just working for Swift classes.
### exceptions which structs are stored on heap
Swift structs are commonly stored on the stack rather than on the heap. However, there are exceptions. If a struct has a dynamic size, or i fa struct is too large, it will be stored on the heap. Also, if a struct value is closed over by a function (like in the examples using closure), the value is stored on the heap so that it persists, even when the scope it’s defined in will exit.