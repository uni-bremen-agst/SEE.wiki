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
A debug session can be started (and configured) from the following buttons in any window (e.g. Code Window):

### Debug Adapter
The debug adapter can be configured by clicking the `Debug Adapter` button (bug icon) which opens a dialog with the following options:
* `Type` - The language of the debug adapter.
    * Sets the default values for `Working Directory`, `File Name` and `Arguments`.
* `Working Directory` - The working directory of the executable.
* `File Name` - The name of the executable.
* `Arguments` - What arguments to passed to the executable.
* `City` - Which city to use for highlighting the code position.

As long as the debug adapter is put into the `Adapters` folder next to the `SEE` folder, the default values should be sufficient.

### Launch Configuration
Each debug adapter type has its own set of launch parameters which can be configured by clicking the `Launch Configuration` button (rocket icon). 

**Before starting a debug session, the launch parameters must be set accordingly.** (e.g. setting which program to debug)

### Starting the session
A debugging session can be started by clicking the `Run` button (green arrow icon).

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