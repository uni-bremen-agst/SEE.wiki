# Project Structure

This pages aims to provide an overview of the most critical project
files and where they are found:

## /Assets/

Most directories in this directory are external plugins, that are
currently managed by git-lfs. Documentation for these plugins should
be sought within that plugin's documentation.

The directories that are written by or managed by the SEE-developing
people are explained below:

### /Assets/Editor

Everything concerning built-in editors.

### /Assets/Models

TODO 

### /Assets/Native

TODO 

### /Assets/SEE

The backend of SEE itself.

### /Assets/Plugins

Plugins used in SEE.

### /Assets/Parser

Parsers required to show source code in code windows within SEE.

### /Assets/Resources

Resources like audio, video, fonts, prefabs, etc.

### /Assets/SEETests

Tests that do not require UnityUI.

That separation is due to the CI/CD pipeline. 

### /Assets/SEEPlayModeTests

Tests that require UnityUI.

### /Assets/Scenes

The scenes that we currently have.

More information [here](Scenes).

### /Assets/StreamingAssets

Everything that should go into a build.

### /Assets/Trailer

Everything related to the SEE Trailer. 

(Further questions: Rainer Koschke.)

## /Axivion/

Configuration files for the Axivion Dashboard.

(Further questions: Falko Galperin)

## /Data/

Data from software analyses.

Attention: large GXL-Files ( > 10mb) should be compressed with the
xz-Format. Further information [here](GXL).

## /GitScripts/

Scripts managing GITs (version control system) behaviour in this project.

These files are copied by `generateHook.sh/bat` to the 'pre-commit' directory and therefore executed before each git commit.

See [Workflow](Workflow) for more information.

## /Packages/

Settings for the Unity Package Manager.

If you install a new package, the *manifest* file is changed and has
to be commited (if you want to propagate the package installation).

## /ProjectSettings/

Project information files (asset files and project version...)

## /Tools/VsSEEExtension:

Result of a former bachelor project. The idea was that SEE should be
able to open files in Visual Studio and the other way around.

## /.gitattributes

Holds information about which files are managed by git lfs (large file storage).

## /.gitignore

Holds regexes for the files that git should not handle. 

## /.lfsconfig

Git-LFS configuration files.

## /.vsconfig

Visual Studio configuration file. 

## /CurvedUIEditor.asmdef

TODO: maybe deprecated?

## /CurvedUIEditor.asmdef.meta

TODO: maybe deprecated?

## /README.md

The classic README that is shown at the landing page of a GitHub project.

## /SEE.cs

The root file for SEEs C# project.

(should not be of any concern for bachelor project students.)

## /generateCSProj.bat

This file generates csproj files (C# project files) to build the unity
project (on Windows).

More information within the files comments.

## /generateHook.bat & /generateHook.sh

These files copy the files contained in */GitScripts/* to this
projects git pre-commit hooks directory.

*generateHook.bat* is for Windows and *generateHook.sh* for unix-like
systems.

This file should be executed after cloning the repository and before
ever comitting anything.

(See [Workflow](Workflow) for more information.)

## /packages.config

TODO: maybe deprecated?

## /unityProject.vrmanifest

TODO: description required
