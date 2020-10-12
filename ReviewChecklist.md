# Coding Guidelines

## Documentation

* Every declaration **including private and protected** ones must be documented in the [C# documentation comments style](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/documentation-comments).
* All parameters and the return type of a method must be documented. The summary must state preconditions explicitly (e.g., whether or not a parameter may be null).
* Every namespace must be documented. A namespace containing code developed by SEE must be under the root namespace `SEE` or one its descendants. The pyhsical directory structure of code and the logical namespace structure must be the same. If there is a namespace `SEE.X.Y` there must be a file `Y.cs` in the directory `SEE.X.Y` that contains the declaration of the name space with an empty body. In front of the keyword `namespace` there must be a C# summary comment explaining the purpose of this namespace.

## Code Formatting

* The code is formatted using Visual studio's style. Use Ctrl-K F to format your code.

## Coding

* Names must be meaningful. E.g. `tmp` is no meaningful name. An exception are loop-iteration variables, which may be named `i` or `j` etc.
* Explicit typing is always preferred. Keyword `var` should be avoided. It may, however, be used to iterate on key/value pairs of dictionaries (not on keys or values alone).
* Curly brackets must always be used in conditional statements (`if` and all sorts of loops) even if they are optional when there is only one nested statement.
