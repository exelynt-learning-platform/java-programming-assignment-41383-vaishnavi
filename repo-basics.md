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

The .git  folder is a hidden folder created when we initialize a Git repository. It stores Git information such as commit history, branches, configuration, and other internal data.

4. Git File States

Git has three important areas:

1. Working Directory

This is where we create, edit, or delete project files.

2. Staging Area

This is where we prepare changes for the next commit using the `git add` command.

3. Repository

This is where Git saves changes as commits using the `git commit` command.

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


