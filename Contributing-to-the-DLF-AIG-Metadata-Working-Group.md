If you'd like to make a change directly to the site and haven't worked with Github Pages before, please see our page on Getting Started with Github Pages first. 

## Requesting or suggesting a change
If you would like to request a change be made to the site or if you would like to suggest a change, there are two ways to do so:
1. If you have a Github account, [please create a new issue.](https://github.com/DLFMetadataAssessment/DLFMetadataAssessment.github.io/issues) 
2. If you do not have a Github account, you can use [this Google form](https://forms.gle/wman6FpaVbJD9N2X8) to request that a change be made.

## Making a change to the site

**Forking the repository**

To make a change directly to the site, you will first need to fork the repository. To do so, you will need to be signed into your Github account and then click on the Fork icon, which you will find in the top right section of your screen, above the tabs used for navigating through the repository.

For more information, see [Github's documentation on forking a repository.](https://help.github.com/en/articles/fork-a-repo)

**Branch Names**

Once an issue is raised in our GitHub repository, we create a branch with a name based on the issue number it is addressing, i.e. 'issue#1'. The pull request generated to fix Issue 1 is then the merging of that branch into the **master** branch, which feeds into the Github.io website.

You can see and comment on a list of [outstanding issues](https://github.com/DLFMetadataAssessment/Sandbox/issues).

**Pull Requests**

Once you have committed your changes to your branch for a particular issue, submit a pull request to have your changes reviewed. It will be merged by another member of the group. We request that nobody merges their own pull requests.

If your pull request sits for a while, you can submit an email to the [Google Group](https://groups.google.com/forum/#!forum/dlf-aig-metadata-assessment-working-group) asking for it to be reviewed.

### Here's how to make a Git Pull Request for this Jekyll site:

#### The first time you want to contribute

You'll need:

1. Git
2. Ruby 2.4.0 or above
3. Rubygems
4. Bundler
5. Jekyll

In a terminal:

1. clone the repo with ```git clone https://github.com/DLFMetadataAssessment/DLFMetadataAssessment.github.io.git```
2. change to the repository's root directory with ```cd DLFMetadataAssessment.github.io```  
3. run ```bundle install```
4. Continue with step 3 below

#### Subsequent work
1. Make sure you're on the master branch (necessary if you skipped step 9): ```git checkout master```
2. Make sure your master branch is up to date: ```git pull origin master```
3. Start up jekyll: ```bundle exec jekyll serve``` then check [http://localhost:4000](http://localhost:4000)
4. create a new branch for your changes: ```git checkout -b issue#3```
5. make changes, check [http://localhost:4000](http://localhost:4000) to see your changes
6. add your changed files: ```git add {changed-files}``` or ```git add .``` to add all untracked files
7. commit your changes with a message: ```git commit -m "fixes issue #3"```
8. add your branch to the repo: ```git push --set-upstream origin issue#3```
9. switch back to the master branch: ```git checkout master```
10. go to https://github.com/DLFMetadataAssessment/DLFMetadataAssessment.github.io/pulls
11. make a new pull request with base:master and compare:issue-3
12. wait for someone to test your changes and merge (please do not merge your own PRs)
13. start over with step 1 for your next change