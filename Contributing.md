# Git setup

Make sure that Git is configured with your name and email. This will make it easier to track contributions.

There are two ways you can set your name and email. The first method involves editing `.gitconfig` wherever it is located on your machine (usually in your home directory on macOS and Linux) and adding the following lines:
```
[user]
	name = Firstname Lastname
	email = myemail@emailprovider.com
```

The other method is done from the command line. Run the following:
```
~
$ git config --global user.name "Firstname Lastname"

~
$ git config --global user.email "myemail@emailprovider.com" 
```

You can omit the `--global` flag if you want this name and email pair to only affect this project. Just make sure to run the command from within the cloned repo.

# Branching

For development, create new branches off the `develop` branch. All new branches should be based off and merged to the `develop` branch unless the changes are part of hotfix that addresses a major issue. Changes of this nature can be merged into main via PR requesting review from the team lead with a description of why they are urgent. Any PR on main that is not part of the release schedule should include the label `HOTFIX`

New branches shall be named according to the task they are associated with in Jira. Branch names should start with the issue name.

For example, if working on a story called `AAD-001` then the branch should be created as follows:
```
~/Available-Aid
$ git checkout develop

~/Available-Aid
$ git pull --rebase --autostash

~/Available-Aid
$ git checkout -b story/AAD-001

~/Available-Aid
$ git push -u origin story/AAD-001
```

Note: pushes made after this initial push can just be done with `git push`

# Making changes

When you make changes, make sure to commit them with a useful message that starts with your branch name.

For example:
```
~/Available-Aid
$ git commit -am "story/AAD-001: implement refresh button that refreshes list of search results"
```
is better than
```
~/Available-Aid
$ git commit -am "more changes. some features not working"
```
Don't forget to `git push` after committing.

When you are done making changes, make sure your branch has any and all changes made to develop while you were working.

After committing and pushing your final changes and squashing extra commits (see [Squashing commits](#Squashing-commits)), run:

```
~/Available-Aid
$ git checkout develop

~/Available-Aid
$ git pull --rebase --autostash

~/Available-Aid
$ git checkout story/AAD-001

~/Available-Aid
$ git rebase -r develop
```

Resolve conflicts if there are any.

After successfully rebasing, run:
```
~/Available-Aid
$ git push -f
```

**IMPORTANT:** do **not** run another `git pull --rebase --autostash` before running `git push -f` even if `git status` says you are behind.

# Requesting review

When you are ready for review and wish to merge your changes into `develop`, open the project in GitHub and navigate to the `Pull Requests` tab.

![image](https://user-images.githubusercontent.com/28523480/186284088-15bc208f-126f-44e5-aae4-d45740bac918.png)

Select the `New pull request` button on the right.

![image](https://user-images.githubusercontent.com/28523480/186284286-aeab6f02-f6cd-44f0-9fd3-8e6064294ab2.png)

Be sure to change the `base` to `develop` and change `compare` to the branch you wish to merge.

![image](https://user-images.githubusercontent.com/28523480/186284197-dd09053c-c22f-4cd8-a6fa-bf5d935539d3.png)

GitHub should populate the title and description fields automatically but if it doesn't just fill them out with your branch name and a short description of the changes.

Lastly, don't forget to request a review in the upper right hand corner. You can request multiple if you want.

![image](https://user-images.githubusercontent.com/28523480/186284679-93d1c49d-5f4c-400d-88bb-d6c638cb6137.png)

## Not ready for review yet?

Not ready for review yet but want to open a PR? Not a problem. Just follow the steps above but add the `WIP` label on the right and mark the PR as draft by using the dropdown arrow next to `Create pull request`. Sometime draft PR is not available. In this case, just add the `WIP` label and create the PR as normal.

![image](https://user-images.githubusercontent.com/28523480/186285154-e876761e-7376-4b4f-801a-3a29a39a4695.png)

# Helpful tips

## Useful Git aliases

The following Git aliases are helpful but not necessary, especially if you use a Git GUI. To use them, add the following lines to your `.gitconfig`

```
[alias]
	ahead = "!f() { git rev-list $1..HEAD | wc -l; }; f"
	up = pull --rebase --autostash
```

## Squashing commits

If you have a lot of commits inn your PR (more than 3 or 4) please squash them before rebasing to keep the commit history clean.

If you are unfamiliar with squashing, here is a quick guide.

1. Checkout the develop branch and run `git up` if you have set up the alias or `git pull --rebase --autostash`
1. Checkout your branch
1. Run `git ahead develop` if you have set up the alias or `git rev-list develop..HEAD | wc -l`
1. Run `git rebase -i HEAD~x` where `x` is the number returned by the previous command
1. Resolve conflicts if they crop up
1. In the editor that pops up change all `pick`s to `s` except for the first one
1. Write and quit that editor
1. In the next editor comment out all commit messages except the one to keep for the new commit
1. Write and quit that editor
1. After successfully rebasing, run `git push -f`

**IMPORTANT:** do **not** run another `git pull --rebase --autostash` before running `git push -f` even if `git status` says you are behind.



## Rebasing