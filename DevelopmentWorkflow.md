# Development Workflow

When any change is to be made (be they corrections, improvements, or enhancements), 
we follow the following development steps:

1. An issue is created for each requested change with a meaningful title and detailed English description.
2. A developer, D, is assigned to the issue either by the person who submitted the issue, 
   by self selection, or by any other team member.
3. D creates a new branch forking - in general - from the master branch. The name of the 
   branch must reflect its purpose. The number of the issue must be prepended to the name 
   of the branch separated by a dash. For instance, if the branch were to be named _FooBar_ 
   implementing the change request _#100_, the name should be _100-FooBar_.
4. D makes her/his changes. Each commit on this branch must have a meaningful (English) commit message 
   and refer to the issue number in the syntax #N, where N is the number of the issue.
   There are many useful hints on what constitutes a good and meaningful commit message,
   e.g., [here](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53)
   or [here](https://opensource.com/article/22/12/git-commit-message). In essence, a good
   commit message is a summary of the changes made (what) and the rationale for the change (why).
5. When D thinks she/he is ready, D checks whether D's changes conform to our [coding-style guides](https://github.com/uni-bremen-agst/SEE/wiki/ReviewChecklist) and then runs all unit and play-mode tests and verifies that none of these reports
   any problem).
6. D creates a pull request and provides a summary of the changes made in the description of the
   pull request. Then D inspects the diff resulting from his/her changes once more carefully. 
   It is then recommended to ask Copilot for an automated review (select _Copilot_ from the list of reviewers).
6. After the comments of reviewer _Copilot_ have been addressed, D assigns a suitable human reviewer, R, to the pull request. 
   D links the original issue to this pull request. 
   D also puts comments into the form of the pull request explaining how she/he has verified 
   the changes (e.g., created a unit test, ran a system test, did a manual test).
6. Our CI runs automatic checks and adds them to the review discussion. Some of the checks
   provides a suggestion how they should be resolved. D triggers those suggestion or otherwise
   addresses them and when done, resolves them.
6. When all automated review comments have been addressed and resolved, 
   R reviews the changes carefully and makes suggestions in the GitHub code review
   wherever appropriate. R bases her/his judgment also on our [review checklist](ReviewChecklist). 
   Ideally, R runs SEE, too, and checks whether the changes meet the requirements and
   have not broken existing features.
7. D replies to the suggestions made by R in the GitHub code review and implements 
   and commits them in her/his branch. D replies to the comments in the GitHub
   review and marks each of them as resolved (where the comment must explain
   why D believes the review comment to be addressed sufficiently).
8. R goes once more through all changes after the review and the replies
   by D. If R thinks the changes address the issue, she/he approves them at GitHub. 
9. Either Rainer or anyone else with the required permissions merge the pull request into the master.
   The closing comment should contain the phrase "This closes #N" where 
   N is the number of the issue, so that the issue is automatically closed
   in case the pull request was connected to the issue. Automated closing works 
   only when the issue was linked to the pull request and the comment refers 
   to the issue with suitable keywords ("closes" is just one of them). If the 
   issue is not closed automatically, Rainer or Marcel close the issue manually. 
   If the issue was not completely implemented as originally described, 
   the differences are explained in the comment.