# Deleting existing artifacts
We have a storage quota of about 2 GB. Each build—per platform—takes up a bit over 1 GB. Additionally, test results take up 2 MB, while coverage results take up about 100 MB.

Thus, we can't store more than 2 builds at a time (currently, as SEE's repository is not yet public).
As such, if you're manually creating a build for a specific non-master branch (see [Creating Builds](Builds) for details) and getting a "quota exceeded" error, you may need to first clean up old artifacts.

For this purpose, the [Remove old artifacts](https://github.com/uni-bremen-agst/SEE/actions/workflows/remove-artifacts.yml) action has been created.

## Scheduled
**Old artifacts are removed every Monday at 4 AM automatically,** where artifacts older than 1 day are counted as "old" and where the last 4 artifacts[^1] (files) are kept.

[^1]: Test