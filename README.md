# Java Programming Assignment

## GitHub Collaboration Best Practices

### 1. Project Overview

This repository contains Java programming assignments and demonstrates Git and GitHub collaboration practices. It includes a simple Java program and documentation about collaborative development.

### 2. Learning Objectives

- Understand Git and GitHub workflows.
- Create and manage feature branches.
- Use GitHub Issues to track bugs and tasks.
- Create, review, and merge Pull Requests.
- Follow Java project version control best practices.

### 3. Repository Structure

```text
Git-Assignment/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── example/
│                   └── Main.java
├── .gitignore
└── README.md
```

### 4. Java Program

`Main.java` contains a simple Java program that prints a success message.

```java
package com.example;

public class Main {
    public static void main(String[] args) {
        System.out.println("Java project is running successfully!");
    }
}
```

### 5. .gitignore

The `.gitignore` file prevents unnecessary and sensitive files from being committed.

It excludes:
- `*.class` – compiled Java files.
- `target/`, `build/`, `out/` – build output folders.
- `.idea/`, `.vscode/`, `*.iml` – IDE files.
- `.env`, `*.key`, `*.pem` – environment and secret files.

### 6. GitHub Issues

GitHub Issues help teams manage and track project work.

- **Bug reports:** Report errors and unexpected behaviour.
- **Feature requests:** Suggest new functionality.
- **Task tracking:** Divide work into smaller tasks.
- **Discussion:** Discuss problems and possible solutions.
- **Assignment:** Issues can be assigned to team members and tracked until completion.

### 7. Pull Requests

A Pull Request (PR) is a request to merge changes from one branch into another.

The PR process includes:

1. Push changes to a feature branch.
2. Open a Pull Request.
3. Explain the changes in the PR description.
4. Review the code and provide feedback.
5. Make corrections if required.
6. Merge the approved Pull Request.

Pull Requests help maintain code quality and allow team members to review changes before merging.

### 8. GitHub Workflow Followed

The following workflow was completed for this assignment:

1. Switched to the assignment branch.
2. Created the feature branch `feature/github-collaboration-guide`.
3. Added and updated `README.md` and `.gitignore`.
4. Committed the changes with a meaningful commit message.
5. Pushed the feature branch to GitHub.
6. Created Pull Request #1.
7. Merged the Pull Request into `github-collaboration-best-practices-week1-31`.
8. Pulled the merged changes into the local assignment branch.

### 9. Git Best Practices for Java Projects

- **Small commits:** Commit one focused change at a time, such as adding a Java class or updating documentation.
- **Clear messages:** Use messages like `Add Main Java class` instead of `changes`.
- **Ignore compiled files:** Never commit `.class` files or generated build folders.
- **Protect passwords:** Never hardcode database passwords, API keys, or credentials in Java source files.
- **Use environment variables:** Read sensitive configuration from environment variables instead of storing secrets in source code.
- **Feature branches:** Develop new features on separate branches.
- **Code review:** Review changes through Pull Requests before merging.
- **Synchronize:** Pull the latest changes before starting new work.

10. Pull Request Link

(https://github.com/exelynt-learning-platform/java-programming-assignment-41383-vaishnavi/pull/1)

Status: Successfully merged.

