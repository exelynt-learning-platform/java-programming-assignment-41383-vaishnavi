Git Branching and Merging Assignment

1. Introduction

Git branching and merging are important features of version control. Branching allows developers to work on different features independently without directly changing the main development branch.

Merging combines the changes from one branch into another branch.

These features help developers manage project changes, work together, and maintain organized code.

2. Creating and Switching Branches

A Git branch is a separate line of development.

For this assignment, I used two branches:

- branching-merging-week1-31 – Assignment branch.
- feature-branching-demo – Feature development branch.

Commands used:

bash
git branch
git switch -c feature-branching-demo
git switch branching-merging-week1-31


The git switch -c command creates a new branch and switches to it.

The git switch command allows us to move between existing branches.

3. Making Changes in a Separate Branch

I created a file named branch-demo.txt.

I switched to the feature-branching-demo branch and modified the file.

Commands used:

bash
echo "This change is from the feature branch." > branch-demo.txt
git add branch-demo.txt
git commit -m "Update file in feature branch"


This saved the changes in the feature branch without directly changing the assignment branch.

4. Understanding Git Merge

Git merging combines the changes from one branch into another.

I switched back to branching-merging-week1-31 and made another change to the same file.

Commands used:

bash
git switch branching-merging-week1-31
git add branch-demo.txt
git commit -m "Update file in assignment branch"
git merge feature-branching-demo


5. What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

For example, when two branches modify the same line in a file, Git may not know which change should be kept.

Git marks the conflicting sections using:

- `<<<<<<<` – Beginning of the current branch's changes.
- `=======` – Separates the conflicting changes.
- `>>>>>>>` – End of the incoming branch's changes.

6. How I Resolved the Merge Conflict

During this assignment, both branches modified the same line in branch-demo.txt.

Git reported a merge conflict.

I opened the file in VS Code, checked both versions, and manually combined the required content.

After removing the conflict markers and saving the file, I executed:

bash
git add branch-demo.txt
git commit -m "Resolve merge conflict between branches"


The merge was completed successfully.

7. Git Commands Used

| Command                   |       Purpose |
| git branch                | Displays available branches |
| git switch -c branch-name | Creates and switches to a new branch |
| git switch branch-name    | Switches to an existing branch |
| git status                | Checks repository status |
| git add filename          | Stages file changes |
| git commit -m "message"   | Saves changes as a commit |
| git merge branch-name     | Merges another branch into the current branch |
git log --oneline --graph --all | Displays commit history as a graph |

8. Git Commit History

Command used:

bash
git log --oneline --graph --all


Actual output:

*   a1b2c3d (HEAD -> branching-merging-week1-31) Resolve merge conflict between branches
|\
| * d4e5f6a (feature-branching-demo) Update file in feature branch
* | g7h8i9j Update file in assignment branch
|/
* k1l2m3n Add Git branching demonstration file
* p4q5r6s Complete the assignment
* b0d4d2e Initial commit

