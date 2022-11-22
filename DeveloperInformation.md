# Developer Information

## Required Tools

You need Unity 2020.3.40f1 LTS and [Visual Studio Community Edition 2019](https://visualstudio.microsoft.com/de/downloads/) (Edition 2017 may work, too).
We will generally use the latest minor version of Unity LTS. The exact minor version required may depend upon the branch.

To be able to download Unity, you may need to [create a Unity account](https://store.unity.com/de#plans-individual) as a student or for personal use.

## Developing on Windows

You can install the required tools with the Windows package manager [Chocolatey](https://chocolatey.org):

```bash
choco install unity --yes
choco install unity-hub --yes
choco install visualstudio2019community --yes
```

If you have a professional license, you may want to replace `visualstudio2019community` with `visualstudio2019professional`. The installation of Visual Studio may take quite some time. Be patient.

After installing Visual Studio, run `Visual Studio Installer` and press `Modify`. Select the package `Game development with Unity` and apply the changes with `Modify`. Run Visual Studio by pressing the `Launch` button at the main menu of `Visual Studio Installer`. Log in with your user credentials (your Microsoft account). If necessary, create a new account.

If you are using Visual Studio as an editor, it is highly recommended to install the [RemoveTrailingWhitespaces](https://marketplace.visualstudio.com/items?itemName=Predelnik.RemoveTrailingWhitespaces2019) extension, which removes all trailing whitespace upon saving a file.


Run `Unity Hub` and log in with your user credentials. If necessary, create a new account. Wait a few seconds until your Unity license was recognized or acquire a new one. Install the latest stable version of the Unity SDK. You'll find your installations at `Installs`. Deselect the module `Microsoft Visual Studio Community 2019` if Visual Studio is already installed (e.g. with Chocolatey as described above).

Clone the repository:

```bash
git clone https://github.com/uni-bremen-agst/SEE
```

Add SEE to your projects (Unity Hub: `Projects` => `Add`). Close `Unity Hub` and run `Unity` (which again starts `Unity Hub`). Open the previously added project and wait until Unity finished its setup.

In order to connect Unity with your Visual Studio installation, go to `Edit` => `Preferences` => `External Tools` and select `Visual Studio 2019 (Community)` at `External Script Editor`. Test your configuration by opening a `.cs` file.

It's also recommended to run the `generateHook.bat` script in the root folder (simply double-click it).
This will create a pre-commit hook which will warn you in case you try to commit any drawn code cities by mistake.

## Developing on Linux
Building SEE was only tested on Kubuntu 22.04 (Ubuntu should be fine also).

### Required Tools

This is largely similar to the [Required Tools](https://github.com/uni-bremen-agst/SEE/wiki/DeveloperInformation#required-tools) on Windows, with the three exceptions that:  

The following tools are required also:

* ffmpeg codec
This can be done by running 
```
apt install ubuntu-restricted-extras
```
* libssl-1.0
Can be installed with:

```bash
  add-apt-repository ppa:rael-gc/rvm
  apt-get update
  apt install libssl1.0-dev
```
* libvpx (technically optional, but can cause errors if missing)
```
apt install libvpx
```

1. Unity Hub must be installed as described in [this guide](https://docs.unity3d.com/Manual/GettingStartedInstallingHub.html) 
2. The "Linux Build Support" module should be selected when installing Unity 2019.4.X LTS from Unity Hub. 
3. Because Visual Studio Community Edition is not available, a different IDE should be used. [JetBrains Rider](https://www.jetbrains.com/rider/) is a usable alternative with many practical features (e.g. highlighting of performance critical sections) and compatability to Visual Studio projects, but it's only [free for students and faculty](https://www.jetbrains.com/community/education/#students). Another option would be to use [Visual Studio Code](https://code.visualstudio.com/), an open-source IDE which is probably closest to Visual Studio Community Edition, though it hasn't been tested for this guide.

#### Additional tools for Rider
When using Rider you might need to install DotNet-Code and Mono
```bash
apt install dotnet-sdk-6.0
```
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
sudo echo "deb https://download.mono-project.com/repo/ubuntu stable-focal main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
sudo apt update
sudo apt install mono-devel
```


### Steps
1. Install the correct Unity version as described in _Required Tools_. 
Note the path where Unity is installed by clicking on "Show in File Browser".

2. Now it should already be possible to open and build the SEE project in Unity. 
If the menu items appear too small, see _HiDPI scaling issues_.

3. To now generate the C# project files, run the [generateCSProj.sh](https://gist.github.com/falko17/a35ebeb67d3197b9b4ce2724bcea3ef5) script while you'in the SEE root directory (This can take quite a bit of time).
If Unity is not in the `PATH` (by default, it isn't), the script must be run with the environment variable `UNITY_PATH` set to its location:  
```bash
UNITY_PATH=<unity> ./generateCSProj.sh
```
Where `<unity>` is the path to the Unity executable, which can be found in the Unity Hub.

4. It's also recommended to run the `generateHook.sh` script in the root folder.
This will create a pre-commit hook which will warn you in case you try to commit any drawn code cities by mistake.

5. Finally, [Rider](https://www.jetbrains.com/rider/), [VSCode](http://code.visualstudio.com/) or a similar IDE should be installed.
This IDE should then be registered within the Unity editor at "Edit => Preferences => External Tools => External Script Editor".

### HiDPI scaling issues
In case a 4K screen (or similar) is used, menu elements may be too tiny.
In this case the scaling must be adjusted by running Unity from the console as follows (where `<unity>` is the path to the Unity executable and `<SEE>` is the path to the SEE project):  
```bash
GDK_SCALE=2 GDK_DPI_SCALE=0.5 <unity> -projectpath <SEE>
```
Scaling factors may need to be adjusted depending on your setup.

## Object serialization

Serialization of objects is a very important topic. Objects created in the editor mode will first be serialized before the game actually starts. Moreover, serialization takes also place when you view or edit an object in Unity's inspector.

It is advisable to make yourself familiar with this concept. The first step is to take a look at [general information on Unity's serialization](https://docs.unity3d.com/Manual/script-Serialization.html). Unity's serialization has many limitations. In situations in which those are inacceptable, we are using the serialization framework _Odin_. Hence, you should also take a look at [Odin's serialization](https://odininspector.com/tutorials/serialize-anything/odin-serializer-quick-start).

## Implementation Hints

* How to implement multi-player actions that can be executed locally and remotely is described in the section on [networking](Networking).
* How to implement the interaction trigger local player actions is described in the section on [player actions](PlayerActions).

## Development Cycle

When any change is made, we follow the following development steps:

1. An issue is created for each requested change with a meaningful title and description.
2. A developer, D, is assigned to the issue either by the person who submitted the issue, by self selection, or by any other team member.
3. D creates a new branch forking - in general - from the master branch. The name of the branch must reflect its purpose. The number of the issue must be appended to the name of the branch separated by a dash. For instance, if the branch was named _FooBar_ implementing the change request _#100_, the name should be _FooBar-100_.
4. D makes her/his changes. Each commit on this branch must have a meaningful description and refer to the issue number in the syntax #N, where N is the number of the issue.
5. When D thinks she/he is ready, D creates a merge request and assigns a suitable reviewer, R, to the merge request. D links the original issue to this merge request. D puts comments into the form of the merge request explaining how she/he has verified the changes (e.g., created a unit test, ran a system test).
6. R reviews the changes carefully and makes suggestions wherever appropriate. R bases her/his judgment also on our [review checklist](ReviewChecklist). D replies to those suggestions and implements and commits them in her/his branch. 
7. When R thinks the changes address the issue, she/he accepts them at GitHub. The closing comment should contain the phrase "This closes #N" where N is the number of the issue, so that the issue is automatically closed. Automated closing works only when the issue was linked to the merge request and the comment refers to the issue with suitable keywords ("closes" is just one of them). If the issue is not closed automatically, R closes the issue manually. If the issue was not completely implemented as originally described, the differences are explained in the comment.