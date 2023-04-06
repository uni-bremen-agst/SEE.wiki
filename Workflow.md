# Development Workflow

## Setting up the project locally

These are the steps to set up SEE on your local machine:
* TODO: can this be further automated? (Ansible Playbook maybe?)

1. Clone the repository from GitHub: `git clone
   git@github.com:uni-bremen-agst/SEE.git`
   
2. setup your GIT-LFS Credentials at
   [GitLab](https://gitlab.informatik.uni-bremen.de/project-see/see-lfs)
   * if you have 2FA active: find your token under Preferences →
     Generate Access Token
   * we use GIT LFS for large files, they are stored on GitLab
     separately because it has a larger LFS limit

3. install Unity (find the required version in README.md)
   * choose the build support that suits your OS:
     * Windows: Windows Build Support (Mono) 
     * Linux: Linux Build Support
     * Mac: Mac Build Support

4. run the `generateHook.{bat,sh}` script: `./generateHook.sh` on Linux

5. open Unity (can take a while, it has to load a lot the first time
   you open after installation / an update

# Example IDE Setup

* TODO/ENHANCEMENT: IDE-Anbindung (VS + Rider?)

# Git-Workflow / Git LFS

Make sure you work on your own branch, named with the issue number
that it is trying to solve, as follows:

`<issue number>-<description>`

Work on this branch until you think the feature is ready to be merged
into the master branch.

Then follow the [Review Checklist Guidelines](ReviewChecklist) to make
sure that your submitted code follows the conventions used in SEE.

If you are satisfied with your code, create a pull request on GitHub.


