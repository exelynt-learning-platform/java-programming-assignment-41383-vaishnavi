Create and Understand a Git Repository

1. What is a Repository?
A Git repository is a place where Git tracks and manages changes in a project. It stores project files and their version history.

A repository helps developers keep track of changes made to files over time. Whenever we modify, add, or delete a file, Git can track those changes.

It also allows us to:
- Maintain different versions of a project.
- Check who made changes and when they were made.
- Go back to an earlier version if something goes wrong.
- Work with other developers on the same project.
- Manage project code in an organized way.

2. Initializing a Repository

The git init command initializes a new Git repository in the current project folder.

Command used:
git init

3. Understanding the .git Folder

The .git folder is a hidden folder automatically created when we run the git init command.

It is the internal storage area of Git. It contains important information required to manage the repository and track project history.

Some important contents of the .git folder are:

objects: Stores Git objects such as file contents, commits and directory information.

refs: Stores references to branches and tags.

HEAD: Indicates the current branch or commit that we are working on.

config: Stores repository-specific Git settings.

Other files and folders may also be present inside .git.

To identify the hidden folder, I used:

ls -la

This command displays hidden files and folders, including .git.

4. Git File States

Git uses three important file states to track changes in a project.

1. Modified State

When we create a new file or make changes to an existing file in the working directory, Git identifies those changes.

Example: Creating or editing index.txt.

Command:
git status

2. Staged State

After modifying a file, we use the git add command to move the changes into the staging area.

The staging area prepares changes that we want to include in the next commit.

Command:
git add index.txt

3. Committed State

After staging the changes, we use git commit to save them permanently in the repository's history.

A commit records a snapshot of the staged changes with a message.

Command:
git commit -m "Add index file"

Difference Between the Three States

State

Meaning

Command

Modified

File is created or changed

git status

Staged

Changes are ready to commit

git add

Committed

Changes are saved in Git history

git commit

How the Three Areas Are Connected

Working Directory: Files are created and modified here.

Staging Area: Selected changes are prepared here.

Repository: Committed changes are stored here.

The three file states describe the progress of changes through these areas.

5. File Created

I created a file named index.txt containing my first Git repository message.

6. Git Status Output

Command used:
git status

On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.txt

nothing added to commit but untracked files present (use "git add" to track)


