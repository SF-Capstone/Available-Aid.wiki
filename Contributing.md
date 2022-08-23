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

# Requesting review

# Helpful tips

## Useful Git aliases

The following Git aliases are helpful but not necessary, especially if you use a Git GUI. To use them, add the following lines to your `.gitconfig`

```
[alias]
	ahead = "!f() { git rev-list $1..HEAD | wc -l; }; f"
	up = pull --rebase --autostash
```

## Squashing commits

## Rebasing