# Using SSH (preferred method)

Before you can clone a repository using SSH, you must set up your SSH keys with your GitHub account by following these instructions for [adding a new SSH key to your GitHub account](<https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account>).

Navigate to the home page for [Available Aid](<https://github.com/SF-Capstone/Available-Aid>)

From the blue `Code` drop down on the right, select SSH and click the copy icon or manually copy the link to your clipboard as shown in the image below.

![image](https://user-images.githubusercontent.com/28523480/186247341-a1a120b8-d062-4d3c-88c2-0e32994f4578.png)

```
~ 
$ cd workspaces

~/workspaces 
$ git clone git@github.com:SF-Capstone/Available-Aid.git
```

If this is your first time using this SSH key with GitHub, you may get a prompt asking if you would like to trust this host. Type `yes` and hit enter to continue.

# Using HTTPS

Navigate to the home page for [Available Aid](<https://github.com/SF-Capstone/Available-Aid>)

From the blue `Code` drop down on the right, select HTTPS and click the copy icon or manually copy the link to your clipboard as shown in the image below.

![image](https://user-images.githubusercontent.com/28523480/186245810-858113c7-9f5d-4653-8f69-fbf02b043bbd.png)

On your computer, open a terminal and navigate to the directory where you wish to work.

```
~ 
$ cd workspaces

~/workspaces 
$ git clone https://github.com/SF-Capstone/Available-Aid.git
```