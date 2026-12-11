Part 5. Reflection and evidence



Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits.



A commit history is useful because it records the changes made to a project, including the author, date and description of each change. It helps developers track the development process, identify when a bug was introduced and restore an earlier version if necessary. For example, if an error occurs after modifying a feature, developers can review previous commits to identify which changes may have caused the problem. In my practical activity, I created commits such as "Add README for SCM evidence repository", "Add student name to README" and "Add .gitignore", which allowed me to track the changes made to my repository.



Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.



Git is a version control system that runs on my computer and allows me to track changes, create commits, manage branches and merge changes. GitHub is an online platform that hosts Git repositories and provides collaboration features such as pull requests and code reviews. In this practical activity, I used GitHub Skills to practise creating a branch, committing a file, opening a pull request and merging changes through my skills-introduction-to-github repository. I also used Git locally to manage my scm-lab-evidence repository before connecting it to GitHub to push, pull and synchronise changes.



Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?



Working on a separate branch reduces the risk of introducing incomplete or incorrect changes directly into the main branch. It allows developers to make changes independently without affecting the stable version of the project. A pull request also provides an opportunity for changes to be reviewed and checked before they are merged into the main branch. This helps prevent errors, maintain code quality and reduce disruptions when multiple developers work on the same project.



Q4. State which of your commands changed only your computer and which changed GitHub.



Commands such as git init, git add, git commit, git diff, git status, git switch, git merge and git restore changed or inspected files and Git information on my local computer. The git remote add command configured the connection to GitHub locally, while git clone downloaded a copy of the remote repository to my computer. The git push command uploaded my local commits to GitHub, while git pull downloaded and integrated changes from GitHub into my local repository. Through this activity, I learned how Git commands can manage local changes and synchronise work between local and remote repositories.



Part 1: Git Concepts



|Term|Definition|
|-|-|
|Repository|A project folder containing files and their complete version history managed by Git.|
|Working tree (working directory)|The files and folders in the project that I can view and modify.|
|Staging area (index)|An area where I select and prepare changes before saving them in a commit.|
|Commit|A saved snapshot of the staged changes, including a commit message, author and date.|
|Branch|A separate line of development that allows changes to be made independently.|
|Merge|The process of combining changes from one branch into another branch.|
|Remote|A version of the repository hosted on another server, such as GitHub, which can be used to synchronise work.|
|Push / Pull / Clone|Push uploads local commits to a remote repository, pull downloads and integrates remote changes, and clone creates a local copy of a remote repository.|



