
# Git and GitHub Notes

## 1. What is Version Control?

Version control is a system that tracks changes made to files over time. It helps developers maintain different versions of their projects.

## 2. What is Git?

Git is a distributed version control system used to track changes in source code and collaborate with other developers.

## 3. What is GitHub?

GitHub is an online platform used to host Git repositories, share code, and collaborate with developers.

## 4. Important Git Commands

| Command | Description |
|---|---|
| git init | Initializes a Git repository |
| git clone URL | Copies a remote repository |
| git status | Shows modified and untracked files |
| git add . | Stages all changes |
| git commit -m "message" | Saves staged changes |
| git log | Displays commit history |
| git branch | Lists branches |
| git switch -c branch-name | Creates and switches branches |
| git merge branch-name | Merges another branch |
| git remote -v | Displays remote URLs |
| git push | Uploads commits to GitHub |
| git pull | Fetches and integrates remote changes |
| git fetch | Downloads remote updates |

## 5. Git Workflow

1. Create or open a repository.
2. Modify project files.
3. Check changes using git status.
4. Stage files using git add.
5. Save changes using git commit.
6. Upload changes using git push.

## 6. Branching

A branch is an independent line of development.

Create a branch:

    git switch -c feature-branch

List branches:

    git branch

Switch branches:

    git switch branch-name

Branches allow developers to develop features without directly modifying the main branch.

## 7. Merging

Merging combines changes from different branches.

Example:

    git switch main
    git merge feature-branch

After merging, the feature branch changes become part of the main branch.

## 8. Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes made to the same part of a file.

Conflict markers:

    <<<<<<< HEAD
    Current branch changes
    =======
    Incoming branch changes
    >>>>>>> feature-branch

To resolve a conflict:

1. Open the conflicted file.
2. Review both changes.
3. Select or combine the required content.
4. Remove all conflict markers.
5. Save the file.
6. Run git add.
7. Commit the resolved changes.

## 9. Remote Repository

A remote repository is a version of the project hosted on a platform such as GitHub.

Useful commands:

    git remote add origin URL
    git remote -v
    git push -u origin main
    git pull origin main

## 10. .gitignore

The .gitignore file tells Git which files and folders should not be tracked.

Examples:

    *.class
    target/
    build/
    .idea/
    .vscode/

## 11. Conclusion

Git and GitHub help developers manage project versions, track changes, work with branches, resolve conflicts, and collaborate effectively.
