# `git clone` - Justin Sapun

## Brief description
The git clone command allows you to download an existing GitHub remote repository to your local computer. You will then have a local copy of the repository available and are able to start editing files.

### [Link to documentation](https://git-scm.com/docs/git-clone)

## When to use
Whenever you want to begin contributing to a project, you can start by cloning a GitHub repository to your local machine.
## General syntax
Copy the link from the code button on the main git page. Then, in your terminal, type 
<code>
git clone /paste code link here/
</code>

## Example
If you are just joining QSS20 with Professor Haber, you want to first download the course repository. This will allow you to work on activities, problem sets, and practice without using JHub.
Once you are in your desired directory and have the link to the course repository, this is how you would go about cloning the repository:

git clone https://github.com/jhaber-zz/QSS20_public.git

# `git add`

## Brief description
Git add is used as a 'save button' to save your changes locally before committing the changes to GitHub.

### [Link to documentation](https://git-scm.com/docs/git-add)

## When to use

## General syntax

## Example


# `git commit`

## Brief description
Commit is when you're getting ready to push your changes online; it takes everything you've added, adds a unique label you pick, and preps the data for cloud saving. 

### [Link to documentation](https://git-scm.com/docs/git-commit)

## When to use

## General syntax

## Example


# `git push`

## Brief Description: 
Takes whatever has been git add-ed and git commit-ed and pushes it to github, so it can be accessed by other people with access to the github repository.

### https://git-scm.com/docs/git-push

## When to use: 
When you are done working or want whatever you have edited within a github repository to be available to be pulled by other people with access to the repository. 

## General syntax: 
(in command line/console) git push

## Example: 
(in command line/console) git push


# `git status`

## Brief description
git status compares your working directory to the main repo or working branch. It lists which files are modified, which files are staged (ready to be committed), and which files are untracked (not yet being tracked by Git). It also shows branch issues like whether you are behind or ahead of the main branch

### [Link to documentation](https://git-scm.com/docs/git-status)

## When to use
Constantly. When working in git it should be the first and last command you run and if you ran it between every other git command you would not be using it too much. A lot of problems can be prevented or diagnosed with liberal use of git status. 

## General syntax
'git status'
There are flags like -b for branch info and -v for verbose text logs but 95% of the time, just git status is necessary.

## Example
git status
'On branch main
Your branch is up to date with "origin/main".

nothing to commit, working tree clean'

-- credit Sabin Hart

# `git pull`

## Brief description
The "git pull" command can be used to download changes and content from a remote repository, which has been cloned onto the local machine.

credits: Anish Sikhinam

### [Link to documentation](https://git-scm.com/docs/git-pull)

## When to use

## General syntax

## Example