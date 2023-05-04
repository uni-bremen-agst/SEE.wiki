# Development Workflow

## Setting up the project locally

Our code and other files are part of the GitHub repository. Third-party
plug-ins and large data files are managed by Git LFS. The Git LFS
repository is contained in GitLab hosted at the University of Bremen.

These are the steps to set up SEE on your local machine:

1. clone the repository from GitHub: `git clone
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

5. open Unity; this can take a while as Unity has to load a lot the first time
   you open it after installation or a major update

# Example IDE Setup

* TODO/ENHANCEMENT: IDE-Anbindung (VS + Rider?)

