# How to update data (using the command line)

The prerequisite is to have git installed and available on the command line. On Windows install the git-scm tools [here](https://gitforwindows.org/), or see [this tutorial](https://www.atlassian.com/git/tutorials/install-git) for other operating systems. If you are uncertain open your editor and type `git --version`

---

### Open git bash (or alternative command line editor) 

This is assuming that your GitHub account has _write_ access to this repository. If not, you will be required to create your own fork of the repository, where you can make any updates, and from where you can create a _pull request_ just as you would do from a separate branch (see below). 

---

### Get a local copy of the repository
_Skip this step if you already have a local copy_

To _clone_ (make a local copy) the repository navigate to a suitable folder and run:

`git clone https://github.com/HumanRightsMeasurementInitiative/hrmi-dataportal-data.git`

---

### Navigate to the local repository

If you just created your local copy type

`cd hrmi-dataportal-data`

---

### Create a new 'update branch' (if not already present)
_Skip this step if new branch is already present_

To create a new branch type

`git checkout -b new-branch`
(replacing 'new-branch' with a suitable branch name)
 
---

### Checkout update branch (if already present) 
_Skip this step if you just created the branch locally_

To checkout an existing branch type

`git checkout existing-branch`
('existing-branch' being the branch name)

![image](https://user-images.githubusercontent.com/5811956/71007056-a3bf1f80-20e6-11ea-8bef-3869219e3152.png)

If you are unsure what branches exist run

`git fetch origin` and `git branch`

Then make sure you have the latest edits by running

`git pull origin existing-branch`

![image](https://user-images.githubusercontent.com/5811956/71007075-ad488780-20e6-11ea-95df-3cb1ad8ade3f.png)

---

### Edit file locally

1. Open/import the file you wish to update in/to your favourite editor (eg MS Excel)
2. Edit file locally
3. Save file as CSV (.csv), ensuring to use 'Comma' as the CSV delimiter

---

### Write change(s) in your local repository (a process called 'commit')

Back in your command line editor type

`git add --all` to select modified files for commit, then

`git commit -m 'a short message describing your changes'` 

![image](https://user-images.githubusercontent.com/5811956/71006975-81c59d00-20e6-11ea-8675-fd3badf7b9ed.png)

---

### Publish changes to remote repository

Type

`git push origin branch-name` ('branch-name' being the name of your branch)

Enter your GitHub login and password if required

![image](https://user-images.githubusercontent.com/5811956/71006914-635fa180-20e6-11ea-9741-d58c8f59d2ce.png)

---

### Submit a pull request 

Once your changes are online, you can create a pull request to have a repository administrator review and test your changes and update the live version (of the master branch)

To do so 

#### select your updated branch from the branch dropdown on the [repository home page](https://github.com/HumanRightsMeasurementInitiative/hrmi-dataportal-data) or from the [branches page](https://github.com/HumanRightsMeasurementInitiative/hrmi-dataportal-data/branches)

#### click "New pull request" (or "Compare & pull request" if showing)

![image](https://user-images.githubusercontent.com/5811956/71009608-cf440900-20ea-11ea-9be0-6b76b8dcbc3f.png)

#### provide a title and optionally a comment

#### click "Create pull request" and optionally request a review

![image](https://user-images.githubusercontent.com/5811956/71009965-6c9f3d00-20eb-11ea-9476-d504091b299b.png)





