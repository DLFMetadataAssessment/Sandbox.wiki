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
* Now we're ready to push the changes to GitHub and create a pull request.
```git push --set-upstream origin issue#20```
* The above means "push my local branch to a new remote branch. Push it to origin (the remote GitHub repo) and call the branch issue#20."
* Create a pull request and wait for the new GitHub issue branch to be merged into the GitHub master branch.
* When your changes have been merged into the GitHub master branch, they will be live.
