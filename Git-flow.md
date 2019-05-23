We work using [GitHub flow](https://www.atlassian.com/git/tutorials/comparing-workflows) with stable branches for releases. The work is performed in separate branches that merge into the **master** branch. When a new version is released, the **release** branch is created (for example, `release-0.1`). Working with the repository looks like this:

1. Dev-manager creates and assigns the issue to the developer. Developer discuses solution with teammates, adds specification and architecture. After approve go to the next step.

2. From the **master** branch create **your own working branch** named as the issue with its number. For example, the branch for the [issue #14](https://github.com/nirmata/kube-policy/issues/14) should have a name `14-Events_support`.

3. Work only with your own branch, create pull requests to the **master** branch after each stage of development (about the stages see below).

4. Create a final pull request to the **master** branch when the work on the issue is done. The pull request must meet the **requirements**:
* Should be able to merge without conflicts. To resolve conflicts in pull request, merge the actual **master** branch to **your branch** and update the request.
* Should not contain non-compiled code. After each pull request, the **master** branch must be buildable, because at any time, anyone from the team can create **feature branch** from the **master**.
* Should not have unused and commented code, as well as unused resources.
* Should be confirmed by an actual Development Manager of the project.

5. Before creating a new version of the product, the **master** branch is merged to the **release** branch. Then the **release** branch should be used to stabilize project of corresponding version.

6. After pull request is merged to the **master** branch, delete **working branch**.