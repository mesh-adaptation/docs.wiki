This page documents highly recommended practices for contributions to Animate, Goalie, and/or Movement (referred to herein as "the Mesh Adaptation codes". Please read the page in its entirety before starting development work.

## License

[Animate](https://github.com/mesh-adaptation/animate/blob/main/LICENSE), [Goalie](https://github.com/mesh-adaptation/goalie/blob/main/LICENSE), and [Movement](https://github.com/mesh-adaptation/movement/blob/main/LICENSE) have MIT licenses. Please familiarise yourself with their terms.

## GitHub comments

* If you make a comment anywhere in the GitHub API (e.g., on an Issue or PR) and realise it wasn't quite right, **do not** delete the comment. Many users have GitHub configured to send them emails and trying to track down a deleted comment from an email can cause a lot of confusion.
  * Instead of deleting the comment, edit it and use ~~strikeout~~ to delete the offending text. (To do this, put `~~` before and after the text you want to strike out.)
  * For extra clarity, add another comment starting with "Edit:", which explains that what you said was incorrect and why.

## Code comments

* Make sure that comments are used wherever it isn't obvious what a piece of code is doing.
* However, **do not** add comments when it is obvious, e.g.
```
# Rename the function
f.rename("my_function")
```

## Projects

### Mesh Adaptation development board

The three Mesh Adaptation codes and their documentation repo have a shared [Project board](https://github.com/orgs/mesh-adaptation/projects/2/views/1) for ongoing development work.
The project board has five categories:
1. Backlog - Issues that have been flagged but there are not currently any plans to address them.
2. Priority - Issues that have been flagged as important and should be addressed as soon as possible.
3. In progress - Issues for which one or more developers are currently working on addressing.
4. In review - Issues for which there is at least one open Pull Request that has reviewers assigned to it.
5. Done - Issues that have been addressed.

Notice that all five categories refer to Issues. Pull Requests should not be put on the project board.

### Other project boards

During the course of developing the mesh adaptation codes, it may be useful to set up new project boards, e.g., for sprints or hackathons.

## Issues

* If you identify a bug, missing feature, or other issue with one of the codes then raise and Issue for it:
  * New Issue links: [Animate](https://github.com/mesh-adaptation/animate/issues/new/choose), [Goalie](https://github.com/mesh-adaptation/goalie/issues/new/choose), [Movement](https://github.com/mesh-adaptation/movement/issues/new/choose)
* Add labels to your Issue using the right-hand panel, for example identifying whether it relates to a "bug" or an "enhancement". If you think the Issue is of high priority then use the "PRIORITY" label, too.
* Add your new Issue to the [Mesh Adaptation development project board](https://github.com/orgs/mesh-adaptation/projects/2/views/1) and set its status to "Backlog" once the Issue is created. If you used the "PRIORITY" label above then use that status here, too.
* Set the milestone of the Issue to an appropriate upcoming milestone from the drop-down menu.
* If you are happy to take on a particular Issue, add yourself to the list of assignees using the right-hand panel.
* Every Pull Request should have an associated Issue. (Think of Issues like a ticketing system.)

## Pull Requests

When you are ready to start work on an Issue, the recommended workflow is as follows.
1. *Command line:* Check out the `main` branch (or whichever other branch you wish to start work from the head of).
2. *Command line:* Run `git pull` to make sure you have the latest changes.
3. *Command line:* Create a new branch with `git checkout -b XX_<branch_name>`, where `XX` is the Issue number and the branch name uses [snake_case](https://en.wikipedia.org/wiki/Snake_case), e.g., `3_blind_mice`.
4. *Command line:* Whenever you make a change, commit it with a message starting with `#XX`, where again `XX` is the Issue number. This will provide updates to the Issue on progress that has been made (in the next step). Note that formatting checks may cause your commits to fail on the first attempt - see [below](./Coding-Practices#formatting) for details.
5. *Command line:* Once you are happy with your changes, push them to GitHub with `git push`. If this is the first time you have pushed your branch, you will need to set the remote, too, e.g., `git push -u origin 3_blind_mice`.
6. *GitHub:* The first time you push the branch, a URL hint will appear for you to open a corresponding Pull Request (PR). Use that link (or the New Pull Request button) to open a PR.
  * New PR links: [Animate](https://github.com/mesh-adaptation/animate/compare), [Goalie](https://github.com/mesh-adaptation/goalie/compare), [Movement](https://github.com/mesh-adaptation/movement/compare).
7. *GitHub:* Start the PR text box with "Closes #XX.", where `XX` is the Issue number. If your PR addresses multiple issues then replicate this for each of them. These statements create links within GitHub such that merging the PR will close the corresponding Issues. Fill the rest of the text box with details of what the PR sets out to do and how it achieves this.
8. *GitHub:* In the right-hand panel, add yourself to the list of assignees and replicate any labels from the Issue. Do not set a Project - they are for Issues only.
9. *GitHub:* Once you have pushed any changes required to make the [Test Suite](./Coding-Practices#test-suite) pass, assign someone as a reviewer (if in doubt of who to assign, put [jwallwork23](https://github.com/jwallwork23)).
10. *GitHub:* See [below](./Coding-Practices#review-process) for details on the review process. Once the reviewer is happy with the changes, they will approve the changes and leave you to click the green "Merge pull request" button. DO NOT click this button until the PR has been approved.

## Review Process

*[Details of the review process will appear here]*

## Test Suite

*[Details of the test suite will appear here]*

## Formatting

*[Details on formatting will appear here]*