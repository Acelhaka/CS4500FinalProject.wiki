## Forks
There are multiple git workflows for a team listed [here](https://confluence.atlassian.com/bitbucketserver/workflow-strategies-in-bitbucket-server-776639944.html)

We are using the [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)


A fork is a total copy of the main repo including each branch.


 You can commit to your fork and to branches in your fork. 

Whoever owns the main repo needs to create a new empty repo so they can fork their own repo as described [here](https://www.tilcode.com/fork-your-own-repo-on-github/).


When you want to make your changes final you need to merge your fork the main repo with a  [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests).  Which can be done on github[Merging on github](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request)

## Branches 
We are using the GitFlow workflow described here
https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

And here
https://backlog.com/git-tutorial/branching-workflows/

There are 5 branches

 +   Master
 +   Feature branch
 +   Release branch
 +   Hotfix branch
 +   Develop branch 
 
 We won't use the release branch becuase our project is only temporary. 


This repo was set up following this workflow https://skoch.github.io/Git-Workflow/