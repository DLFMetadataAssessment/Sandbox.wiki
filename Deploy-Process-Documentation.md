* Clone the GitHub repo to your local machine
```git clone https://github.com/DLFMetadataAssessment/Sandbox.git```
* Change into the repo directory
```cd Sandbox```
* Create a branch for the issue you want to work on
```git checkout -b 'issue#xx'```
* Make changes to the code
* Look at the files that have changed
```git status```
* Add the files that have changed to be staged for the commit
```git add .``` 
or to add specific files:
```git add _entries/filename.md```
* Commit after all files have been added with a descriptive message 
``` git commit -m 'resolves issue#xx'``` or ```git commit -m 'add entry for fun new info'```
* Look at your remote branches
```git remote -v```
* You should just see the GitHub repo, but we would like to test the changes on Heroku first. This means we'll push the same commit to Heroku. First, we'll add a remote connection to Heroku.
```git remote add heroku https://git.heroku.com/dlfaigmwgdev.git```
* Heroku will only deploy from the master branch. 
```git push heroku issue#20:master```
* The above means "push to the Heroku git repo from my local issue#20 branch and push from my local issue#20 branch to the Heroku master branch"
* Look at the changes on [https://dlfaigmwgdev.herokuapp.com/](https://dlfaigmwgdev.herokuapp.com/) and ensure that all is well.
* Now we're ready to push the changes to GitHub and create a pull request.
```git push --set-upstream origin issue#20```
* The above means "push my local branch to a new remote branch. Push it to origin (the remote GitHub repo) and call the branch issue#20."
* Create a pull request and wait for the new GitHub issue branch to be merged into the GitHub master branch.
* When your changes have been merged into the GitHub master branch, they will be live.

###This is too complicated! 
* Yes. Yes it is. 
* The main reason for maintaining two remote repos is to have the ability to preview changes before they get merged to the master branch on GitHub pages. Anything on the master branch on GitHub will essentially be live for the world to see and we want to preview changes before this happens.
* Heroku offers excellent integration with GitHub and enables automatic deploys from any branch or pull request. This worked when we had only one repo. The site has grown to include multiple repos and these are integrated as submodules. For more on submodules, see [https://git-scm.com/book/en/v2/Git-Tools-Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
* Heroku is not currently deploying submodules from GitHub. Submodules can only be deployed on Heroku from the master branch of a Heroku git repository.
* In order to preview changes and ensure the full site is building as expected, we've got to push the new branch with changes to the Heroku master branch. This is set to deploy automatically to [https://dlfaigmwgdev.herokuapp.com/](https://dlfaigmwgdev.herokuapp.com/).
* Once everything appears to be working on Heroku, push the branch to a GitHub remote issue (not master) branch and create a pull request. Once changes are merged into the GitHub master branch, GitHub pages will automatically deploy those changes.

