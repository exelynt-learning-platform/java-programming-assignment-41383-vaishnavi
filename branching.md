 Git Branching and Merging Assignment

1. Introduction

Git branching and merging help developers work on different features independently. A branch allows us to make changes without directly affecting another branch.

Merging combines changes from one branch into another branch.

2. Creating and Switching Branches

A Git branch is a separate line of development.

For this assignment, I used two branches:

- branching-merging-week1-31 – Assignment branch.
- feature-branching-demo – Feature branch.

Commands used:

bash
git branch
git switch -c feature-branching-demo
git switch branching-merging-week1-31


The `git switch -c` command creates a new branch and switches to it. The `git switch` command switches to an existing branch.

3. Making Changes in a Separate Branch

First, I created `branch-demo.txt` in the assignment branch and committed it.

Then I switched to the feature branch and changed the file.

Commands used:

bash
echo "Welcome to the Git branching assignment." > branch-demo.txt
git add branch-demo.txt
git commit -m "Add initial branching demo file"

git switch -c feature-branching-demo

echo "This change is from the feature branch." > branch-demo.txt
git add branch-demo.txt
git commit -m "Update file in feature branch"


The feature branch change was saved in a separate commit.

4. Merging Branches

After making a change in the feature branch, I switched back to the assignment branch and modified the same line.

Commands used:

bash
git switch branching-merging-week1-31
echo "This change is from the assignment branch." > branch-demo.txt
git add branch-demo.txt
git commit -m "Update file in assignment branch"

git merge feature-branching-demo


Git reported a merge conflict because both branches modified the same line.
 5. What Is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

In this assignment, the conflicting content was:

text
<<<<<<< HEAD
This change is from the assignment branch.
=======
This change is from the feature branch.
>>>>>>> feature-branching-demo


- `<<<<<<< HEAD` marks the current branch's changes.
- `=======` separates the two versions.
- `>>>>>>> feature-branching-demo` marks the incoming branch's changes.

6. How I Resolved the Merge Conflict

I opened `branch-demo.txt` in VS Code and checked both versions.

I combined the required content and removed all conflict markers.

Final file content:

text
Welcome to the Git branching assignment.
This change is from the assignment branch.
This change is from the feature branch.
The merge conflict has been resolved successfully.


Then I staged the resolved file and committed the merge:

bash
git add branch-demo.txt
git commit -m "Resolve merge conflict between branches"


The merge was completed successfully.

7. Git Commands Used

| Command | Purpose |
|---|---|
| `git branch` | Displays available branches |
| `git switch -c branch-name` | Creates and switches to a new branch |
| `git switch branch-name` | Switches to an existing branch |
| `git status` | Checks repository status |
| `git add filename` | Stages file changes |
| `git commit -m "message"` | Saves changes as a commit |
| `git merge branch-name` | Merges another branch into the current branch |
| `git log --oneline --graph --all` | Displays commit history as a graph |

8. Git Commit History

Command used:

bash
git log --oneline --graph --all


Actual output from my terminal:

text
*   4f3001e (HEAD -> branching-merging-week1-31) Resolve merge conflict between branches
|\
| * 2a90121 (feature-branching-demo) Update file in feature branch
* | d77ec3c Update file in assignment branch
|/
* 045b7e9 Add initial branching demo file
* 9404a62 (origin/branching-merging-week1-31) Complete the assignment
| * 2a9d9a8 (origin/git-repository-basics-week1-31, git-repository-basics-week1-31) Improve Git repository and file state explanations
| * b9cacdb Complete the assignment
|/
| * f5cf5cb (origin/tracking-changes-with-git-week1-31, tracking-changes-with-git-week1-31) Document Git workflow and commit history
| * 4ea1a5f Update personal introduction
| * 5b26102 Add Git learning notes
| * 52c6185 Add personal introduction file
| * 186d3ab Complete the assignment
|/
| * 4fa15fd (origin/git-installation-setup-week1-31, git-installation-setup-week1-31) Fix Git setup assignment
| * 5baa9ee Complete the assignment
|/
```

