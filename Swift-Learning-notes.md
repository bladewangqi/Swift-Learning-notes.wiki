# Swift Learning notes
## Structs
### In Swift prefer using Structs, since
* Performance, structs are much better than objects, since structs are using stack which is faster than heap used by objects.
* Mutability, structs are safer especially with multiple-thread case. Immutable means no unexpectable results.

### isUniquelyReferencedNonObjC function
Swift function **isUniquelyReferencedNonObjC**, which checks whether an instance of a class is uniquely referenced. But just working for Swift classes.