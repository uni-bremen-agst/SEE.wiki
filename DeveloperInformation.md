# Developer Information

## Required Tools

You need Unity 2019.4 LTS (Unity 2020 will not work) and [Visual Studio Community Edition 2019](https://visualstudio.microsoft.com/de/downloads/) (Edition 2017 may work, too).
We will generally use the latest minor version (X) of Unity [2019.4.X](https://unity.com/releases/2019-lts) LTS. The exact minor version required may depend upon the branch.

To be able to download Unity, you may need to [create a Unity account](https://store.unity.com/de#plans-individual) as a student or for personal use.

Although Unity runs on Linux, too, we recommend to use Windows as a platform because we have no experience with Unity on Linux yet.

You can install the required tools with the Windows package manager [Chocolatey](https://chocolatey.org):

```bash
choco install unity --yes
choco install unity-hub --yes
choco install visualstudio2019community --yes
```

If you have a professional license, you may want to replace `visualstudio2019community` with `visualstudio2019professional`. The installation of Visual Studio may take quite some time. Be patient.

After installing Visual Studio, run `Visual Studio Installer` and press `Modify`. Select the package `Game development with Unity` and apply the changes with `Modify`. Run Visual Studio by pressing the `Launch` button at the main menu of `Visual Studio Installer`. Log in with your user credentials (your Microsoft account). If necessary, create a new account.

Run `Unity Hub` and log in with your user credentials. If necessary, create a new account. Wait a few seconds until your Unity license was recognized or acquire a new one. Install the latest stable version of the Unity SDK. You'll find your installations at `Installs`. Deselect the module `Microsoft Visual Studio Community 2019` if Visual Studio is already installed (e.g. with Chocolatey as described above).

Clone the repository:

```bash
git clone https://github.com/uni-bremen-agst/SEE
```

Add SEE to your projects (Unity Hub: `Projects` => `Add`). Close `Unity Hub` and run `Unity` (which again starts `Unity Hub`). Open the previously added project and wait until Unity finished its setup.

In order to connect Unity with your Visual Studio installation, go to `Edit` => `Preferences` => `External Tools` and select `Visual Studio 2019 (Community)` at `External Script Editor`. Test your configuration by opening a `.cs` file.

## Object serialization

Serialization of objects is a very important topic. Objects created in the editor mode will first be serialized before the game actually starts. Moreover, serialization takes also place when you view or edit an object in Unity's inspector.

It is advisable to make yourself familiar with this concept. The first step is to take a look at [general information on Unity's serialization](https://docs.unity3d.com/Manual/script-Serialization.html). Unity's serialization has many limitations. In situations in which those are inacceptable, we are using the serialization framework _Odin_. Hence, you should also take a look at [Odin's serialization](https://odininspector.com/tutorials/serialize-anything/odin-serializer-quick-start).

## Development Cycle

When any change is made, we follow the following development steps:

1. An issue is created for each requested change with a meaningful title and description.
2. A developer, D, is assigned to the issue either by the person who submitted the issue, by self selection, or by any other team member.
3. D creates a new branch forking - in general - from the master branch. The name of the branch must reflect its purpose. The number of the issue must be appended to the name of the branch separated by a dash. For instance, if the branch was named _FooBar_ implementing the change request _#100_, the name should be _FooBar-100_.
4. D makes her/his changes. Each commit on this branch must have a meaningful description and refer to the issue number in the syntax #N, where N is the number of the issue.
5. When D thinks she/he is ready, D creates a merge request and assigns a suitable reviewer, R, to the merge request. D links the original issue to this merge request. D puts comments into the form of the merge request explaining how she/he has verified the changes (e.g., created a unit test, ran a system test).
6. R reviews the changes carefully and makes suggestions wherever appropriate. R bases her/his judgment also on our [review checklist](ReviewChecklist). D replies to those suggestions and implements and commits them in her/his branch. 
7. When R thinks the changes address the issue, she/he accepts them at GitHub. The closing comment should contain the phrase "This closes #N" where N is the number of the issue, so that the issue is automatically closed. Automated closing works only when the issue was linked to the merge request and the comment refers to the issue with suitable keywords ("closes" is just one of them). If the issue is not closed automatically, R closes the issue manually. If the issue was not completely implemented as originally described, the differences are explained in the comment.