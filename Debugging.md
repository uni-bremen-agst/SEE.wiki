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
A debug session can be started (and configured) from the following buttons in any window (e.g. Code Window):<br>
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/be3337b2-ace7-47ae-bb20-cbeb20adb30b)


## Adapter Configuration
The debug adapter can be configured by clicking the `Debug Adapter` button (bug icon) which opens a dialog with the following options:
* `Type` - The language of the debug adapter.
    * Sets the default values for `Working Directory`, `File Name` and `Arguments`.
* `Working Directory` - The working directory of the executable.
* `File Name` - The name of the executable.
* `Arguments` - What arguments to passed to the executable.
* `City` - Which city to use for highlighting the code position.

As long as the debug adapter is put into the `Adapters` folder next to the `SEE` folder, the default values should be sufficient.

## Launch Configuration
Each debug adapter type has its own set of launch parameters which can be configured by clicking the `Launch Configuration` button (rocket icon). 

**Before starting a debug session, the launch parameters must be set accordingly.** (e.g. setting which program to debug)

## Starting the session
A debugging session can be started by clicking the `Run` button (green arrow icon).

## Action Bar
After starting a debug session, on the top of the screen appears a action bar:<br>
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/9dd100ff-6732-4946-8ca3-f51941369b47)

The bar includes action for controlling the execution:
* Continue
* Pause
* Step Over
* Step In
* Step Out
* Stop

The bar also includes actions for:
* Open the `Console` Window
* Open the `Variables` Window
* Highlight the `Code Position`
  * in the code window and city

## Console
The console displays messages from the debugged program.

### Filtering
The messages can be filtered with search and by channel:
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/24954c93-0c11-427b-b3ec-298282217e85)

### Interactive Evaluation
During a debug session the user can evaluate expressions interactively:<br>
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/5b7b8288-9b26-4ea3-8ed6-1d9e56d28b94)

Result:<br>
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/3fda4f46-cce6-431d-9587-b4c50d499bb9)

## Variables Window
> Can be opened through the button on the action bar.

![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/f8da3b98-2d5f-4d16-9630-c85392869a20)


## Code Window
### Hovering
Variables can be inspected through hovering in a code window.<br>
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/e28a042f-c3f5-4d03-85b1-2372288788a8)

### Breakpoints
Can be set on the left side of Code Windows.<br>
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/00bb9f8e-a1e6-4290-8afd-193bd15b16ff)

Note:
If long lines are wrapped, the positions of the breakpoint indicators are misaligned on all following lines.<br>
![image](https://github.com/uni-bremen-agst/SEE/assets/50866361/f68d7ea6-e398-4bf0-9f15-04e0ef3a5a58)


