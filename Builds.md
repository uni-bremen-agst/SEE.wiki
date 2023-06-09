# Creating SEE executables

There are two main ways to create SEE executables:
- via GitHub Actions, or
- by creating the build locally.

## Via CI (recommended)
This is the recommended method due to its simplicity.
Getting the latest `master` build is the easiest, since it is built automatically,
otherwise refer to "Manual build" below.

> _Note_: Builds will be deleted from GitHub 30 days after creation.

### Latest `master`
![image](https://github.com/uni-bremen-agst/SEE/assets/10247603/86a2d2e4-65d8-45a3-aa6c-cfc8b88ef87e)

1. Go to the SEE [repository homepage](https://github.com/uni-bremen-agst/SEE).
2. The latest commit will be displayed at the top. Click on the little green checkmark on the right (pictured above).
   * _Note:_ If there is instead a yellow circle, the build is still being created. You can click on it as well to track the progress, but no builds will be available yet. If there is a red X instead, this is bad and means you should complain in the Mattermost `~Entwicklung` channel.
3. Click on "Details" next to the first option in the list.
4. Click on "Summary" at the top left.
5. On the page that should now be open, scroll down to the "Artifacts" section. You should be able to simply download your build here.

### Manual build
> *This should only be necessary if you want to create builds for a pull request that has not yet been merged into `master`.*

A manual build can be triggered from the [Actions tab](https://github.com/uni-bremen-agst/SEE/actions):
1. Under ["Test and build SEE"](https://github.com/uni-bremen-agst/SEE/actions/workflows/main.yml), click on "Run workflow".
2. Select the branch and the platforms for which to build, and click "Run workflow" to start the build pipeline manually.
3. Wait for a bit, it can take up to a minute for the new workflow to appear here. Once it has appeared, it should look like the following, which indicates the build is still being created:  
![image](https://github.com/uni-bremen-agst/SEE/assets/10247603/1f975681-4586-458e-a8c8-bff58bb909a6)
4. Creating a build may take up to 45 minutes each (i.e., if you create both Windows and Linux builds, it may take 1.5 hours). Once the build is finished, the spinning yellow circle will be replaced with a green checkmark. Note that manually triggered builds only clone the repository and do not run any static checks or tests, so the run as a whole should not take much *longer* than 1.5 hours as well.
5. Click on the finished workflow run.
6. On the page that should now be open, scroll down to the "Artifacts" section. You should be able to simply download your build here.

For more information, see [this documentation page from GitHub](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow).

## Locally
1. Open SEE in the Unity Editor.
2. Open "File->Build Settings".
3. Choose your desired platform (Windows and Linux builds are supported).
4. Click on "Build", and select the directory in which to build SEE.
