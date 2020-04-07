# Coding Guidelines

## Documentation

* Every declaration **including private and protected **ones must be documented in the [C# documentation comments style](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/documentation-comments).
* All parameters and the return type of a method must be documented. The summary must state preconditions explicitly (e.g., whether or not a parameter may be null).

## Code Formatting

* The code is formatted using Visual studio's style. Use Ctrl-K F to format your code.

## Coding

* Names must be meaningful.
* Explicit typing is always preferred. Keyword `var` should be avoided. It may, however, be used to iterate on key/value pairs of dictionaries (not on keys or values alone).
