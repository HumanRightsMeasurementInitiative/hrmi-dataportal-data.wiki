# How to update data (GitHub Desktop)

The prerequisite is to have GitHub Desktop installed (available for Windows and Mac) from [here](https://desktop.github.com/). Please also refer to the [online help](https://help.github.com/en/desktop/contributing-to-projects).

---

### Open GitHub Desktop and log in using your GitHub credentials

This is assuming that your GitHub account has _write_ access to this repository. If not, you will be required to create your own fork of the repository, where you can make any updates, and from where you can create a _pull request_ just as you would do from a separate branch (see below). 

---

### Get a local copy of the repository
_Skip this step if you already have a local copy_

To _clone_ (make a local copy) the repository click the "Clone a repository from the Internet":

![image](https://user-images.githubusercontent.com/5811956/71011278-76c23b00-20ed-11ea-9e33-4d5b03887365.png)

... select the '/hrmi-dataportal-data' repository, specify a location on your computer and click "Clone"

![image](https://user-images.githubusercontent.com/5811956/71011442-b12bd800-20ed-11ea-872d-7d2fa8e05941.png)

---

### Create a new 'update branch' (if not already present)
_Skip this step if new branch is already present_

To create a new branch click on the branch dropdown above and click "New branch"

![image](https://user-images.githubusercontent.com/5811956/71011620-0962da00-20ee-11ea-969c-89fdad6fe9a6.png)

Then enter a descriptive branch name (without white spaces) and click "Create Branch"

GitHub Desktop will automatically select the newly created branch
 
---

### Checkout update branch (if already present) 
_Skip this step if you just created the branch_

To checkout an existing branch select it from the branch dropdown above

![image](https://user-images.githubusercontent.com/5811956/71011927-8db55d00-20ee-11ea-8afa-f5d0cca26139.png)

---

### Edit file locally

1. Open/import the file you wish to update in/to your favourite editor (eg MS Excel for small changes, text editor for replacing entire file)
2. Edit file 
3. Save file as CSV (.csv), ensuring to use 'Comma' as the CSV delimiter

[[Update CSV files with Excel]]

---

### Write change(s) in your local repository (a process called 'commit')

Back in GitHub Desktop you should see a list of changed files and the changes of the selected file showing on the right (where you can scroll down and review your changes)

![image](https://user-images.githubusercontent.com/5811956/71012689-c6096b00-20ef-11ea-99cb-417d94fe8665.png)

To add these changes to your local repository enter a commit message and press the 'Commit to branch-name' button at the bottom.

---

### Publish changes to remote repository

If the branch has been newly created click "Publish branch"

![image](https://user-images.githubusercontent.com/5811956/71012837-010b9e80-20f0-11ea-85f0-c1262cd3ad07.png)

Otherwise click "Push origin" 

---

### Submit a pull request 

Once your changes are online, you can create a pull request to have a repository administrator review and test your changes and update the live version (of the master branch)

To do so click on "Create Pull Request" (in GitHub Desktop)

![image](https://user-images.githubusercontent.com/5811956/71013191-93ac3d80-20f0-11ea-917c-446fbc3cfbda.png)

#### Provide a title and optionally a comment (online at GitHub.com)

#### Click "Create pull request" and optionally request a review

![image](https://user-images.githubusercontent.com/5811956/71013366-e128aa80-20f0-11ea-86b0-5ed1e1952d95.png)





