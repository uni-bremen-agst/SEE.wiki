# Debugging
<!-- TODO -->

## Debug Adapters
> To debug a program in SEE a executable debug adapter for that language is needed.

It is recommended to put the debug adapters into the folder `Adapters`, right next to the SEE folder:
```
* SEE/
* Adapters/
    * netcoredbg/
    * js-debug/
    * vscode-mock-debug/
    * ...
```

Here is a list of tested debug adapters:
| Debug Adapter | Languages | Notes |
|:---:|:---:|:---:|
| [netcoredbg](https://github.com/Samsung/netcoredbg) | C# / .NET Core | |
| [JavaScript](https://github.com/microsoft/vscode-js-debug) | JavaScript | |
| [GDB](https://www.sourceware.org/gdb/) | C<br/>C++<br/>Rust<br/>... | |
| [Mock Debug](https://github.com/microsoft/vscode-mock-debug) | - | TypeScript files must be compiled to JavaScript.<br/>(With `npm install` and `npm run compile`</li></ol>) |


A more detailed list of available debug adapter executables can be found here: [nvim-dap: Debug Adapter installation](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation)
<br/>
The official list mainly contains debug adapters that have released tailored versions for specific IDEs: [Debug Adapters](https://microsoft.github.io/debug-adapter-protocol/implementors/adapters/)

## Starting a Debug Session
> TODO

## The Debugging UI
> TODO

### Action Bar
> TODO

### Console
> TODO

### Variables
> TODO

### Code Window
> TODO