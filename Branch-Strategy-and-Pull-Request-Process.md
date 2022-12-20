# Branch Strategy
For this project we will be using the Gitflow branching strategy.  The reasons for this are... I like it better than trunk based development.  If you are unfamiliar with Gitflow, I highly recommend you read the following link:

https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

Essentially, we will have 2 "main" branches, master and development.  The process we follow looks like this:
* The master branch is what is currently running in the production environment.
  * Pull requests to master should always come from the development branch.  Since we will not be release continuously initially, we will not do hot fixes at the moment.
* The development branch can be seen as our "working" branch
  * When you begin to work on a feature or other story, you will start by creating a new branch that is based on the "development" branch <br>
![image](https://user-images.githubusercontent.com/51974523/208575899-45f80ad1-c828-4d4e-9b4c-a2d5e56c44a8.png)
  * Branches should follow the below naming convention:<br>
    ` [Issue Number]_[Title of Issue] `
  * Using the following issue as an example, the new feature branch would be:
![image](https://user-images.githubusercontent.com/51974523/208577036-27585329-0f91-4ae9-a115-b0475961b8fc.png) <br>
    ` 9_Onboarding_Pull_Request_and_Review_Process `
* With your new branch, you will complete the issue to meet the acceptance criteria
* Once you are finished working, you will submit a pull request to merge your feature branch with development
  * See the PR creation section below for more details
* Once enough features have been completed to warrant a new production release, I will create a PR for the development branch to merge with master
<hr>
# Pull Request Process
## Before Creating the PR
* Before submitting a pull request:
  * Confirm that your local is able to build and run successfully for any project you have worked on.
    * For instance, run the frontend and backend locally if you made changes to the site an ensure it runs.
  * Confirm all unit tests in the project pass successfully (not just tests you've created for this issue)
  * Rebased with the development branch prior to submitting your PR to avoid merge conflicts

## Creating the PR
* To create your pull request, follow the below steps:
  * Click the button on the repository main page (you may also use the similar button under the "Pull Requests" tab:<br>
![image](https://user-images.githubusercontent.com/51974523/208581549-a27fc7f6-42fb-4b50-bd0a-86ec20c4fce9.png)
  * On the next screen, ensure the branch you worked on is being pulled into the "development" branch.  Review the changes your commits contain and ensure nothing is missing.  Click "Create Pull Request".
  * On the "Open a Pull Request" screen, make sure the title of your PR relates to the issue you worked and add some comments to detail the changes you've made.  
    * Comments should at most provide a quick overview of the changes
    * Again confirm the correct branch is being pulled into development
    * Click "Create Pull Request"
![image](https://user-images.githubusercontent.com/51974523/208579374-507e4323-c7f3-44f6-b4a0-1f58897b138e.png)

 * PR creation: 
![image](https://user-images.githubusercontent.com/51974523/208580385-e9eb952d-7c27-449c-a2d3-c6908a121f19.png)

* PR approved (delete): 
![image](https://user-images.githubusercontent.com/51974523/208580728-6abe84eb-12fe-486b-bf4f-a4b0a2141f12.png)


  * Pull request guide for GitHub:
    * https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request
  * Ensure you link your associate story with the pull request so it closes automatically upon completion

Once the pull request is submitted:
  * Code will be reviewed to confirm that coding requirements are met
    * If there are comments on the pull request, all comments must be resolved prior to completion of the PR
  * Once your PR is merged successfully, delete your branch and change your story to "Done" if not done automatically
  