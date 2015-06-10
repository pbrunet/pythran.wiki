# Convention

## C++

* Implementation details should be in a `details namespace`.
* Every interface type for integer should be `long` type.
* Interface function should return None (and not void).
* We should have one function per file and every C++ file have its own include equivalent. Includes headers have to be included before every other files.
* We should use the {...} notation when we call return type constructor as often as possible.
* We should prefer `using` to `typedef`
* `=default`, `=delete` constructors are good, we should use it more.