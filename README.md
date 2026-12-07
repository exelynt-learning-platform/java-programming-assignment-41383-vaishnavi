# Version Control Project using Git & GitHub

## 1. Project Overview

This project demonstrates the fundamentals of Git and GitHub version control.

It includes a simple Java HelloWorld program and documentation explaining Git commands, repository management, branching, merging, remote repositories, and conflict resolution.

## 2. Project Structure

```text
Git-Assignment/
│
├── .gitignore
├── README.md
├── src/
│   └── HelloWorld.java
├── notes/
│   ├── git-notes.md
│   └── branch-demo.txt
└── repository-basics/
    └── index.txt
```

## 3. Technologies Used

- Java
- Git
- GitHub
- Git Bash
- Notepad

## 4. How to Run the Java Program

### Prerequisites

- Install Java JDK.
- Install Git.
- Clone or download the repository.

### Compile the program

```bash
javac src/HelloWorld.java
```

### Execute the program

```bash
java -cp src HelloWorld
```

### Expected Output

```text
Hello, World!
Welcome to Git and GitHub!
This is my Week 1 Final Test Project.
```

## 5. Git Commands Used

| Command | Purpose |
|---|---|
| git init | Initialize a repository |
| git status | Check file status |
| git add | Stage changes |
| git commit | Save changes |
| git branch | List branches |
| git switch | Switch branches |
| git merge | Merge branches |
| git remote -v | Display remote repositories |
| git push | Upload changes |
| git pull | Download changes |
| git log --oneline --graph --all | View commit history |

## 6. Branching and Merging

Git branches allow developers to work on separate features independently.

A feature branch was created using:

```bash
git switch -c feature/git-workflow-demo
```

Changes were committed separately on the feature branch and the assignment branch.

The feature branch was merged into the assignment branch using:

```bash
git merge feature/git-workflow-demo
```

## 7. Merge Conflict Resolution

A merge conflict occurred because both branches added different content to the same file.

The conflicted file was:

`notes/branch-demo.txt`

The conflict was resolved by keeping both branch changes and removing Git conflict markers.

The resolved file contains:

```text
This line was added in the assignment branch.
This line was added in the feature branch.

The merge conflict was resolved successfully.
```

The conflict resolution was committed successfully.

## 8. Remote Repository

The project is maintained using a local Git repository connected to GitHub.

**GitHub Repository:**

https://github.com/exelynt-learning-platform/java-programming-assignment-41383-vaishnavi

The assignment branch is:

`git-github-version-control-essentials-for-developers-week1-31`

The changes were pushed to the remote repository using:

```bash
git push origin git-github-version-control-essentials-for-developers-week1-31
```

## 9. Actual Git Commit History

The following is the actual commit history generated using:

```bash
git log --oneline --graph --all
```

```text
*   f990e9f Resolve merge conflict between feature and assignment branches
|\
| * 4beab9b Add feature branch demonstration
* | 8195692 Add assignment branch version of demo
|/
* f1d0d71 Add repository basics documentation
* dc0ff25 Expand Git notes with branching merging and conflicts
* bd0376a Improve README with project overview and setup instructions
* 7cb04bd Add gitignore to exclude compiled and IDE files
* 3e2985e Add HelloWorld Java program and Git notes
```

This history demonstrates multiple meaningful commits, feature branch creation, independent changes, merging, and merge conflict resolution.

## 10. Conclusion

This project provides practical experience with Java programming, version control, Git commands, repository management, branching, merging, conflict resolution, and GitHub collaboration.