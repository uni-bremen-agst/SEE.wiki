# Creating SEE executables

## Via CI (recommended)

### Latest `master`
**TODO**

### Manual build
> *Note: This should only be necessary if you want to create builds for a pull request that has not yet been merged into `master`.*

A manual build can be triggered from the [Actions tab](https://github.com/uni-bremen-agst/SEE/actions):
1. Under ["Test and build SEE"](https://github.com/uni-bremen-agst/SEE/actions/workflows/main.yml), click on "Run workflow".
2. Select the branch and the platforms for which to build, and click "Run workflow" to start the build pipeline manually.
3. Wait for a bit, it can take up to a minute for the new workflow to appear here. Once it has appeared, it should look like the following, which indicates the build is still being created:
![image](https://github.com/uni-bremen-agst/SEE/assets/10247603/1f975681-4586-458e-a8c8-bff58bb909a6)
4. Creating a build may take up to 45 minutes each (i.e., if you create both Windows and Linux builds, it may take 1.5 hours). Once the build is finished, the spinning yellow circle will be replaced with a green checkmark.
5. **TODO**

For more information, see [this documentation page from GitHub](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow).

## Locally
**TODO**
