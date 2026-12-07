

\# Version Control Project using Git \& GitHub



\## 1. Project Overview



This project demonstrates the fundamentals of Git and GitHub version control.



It includes a simple Java HelloWorld program and documentation explaining Git commands, repository management, branching, merging, remote repositories, and conflict resolution.



\## 2. Project Structure



```text

Git-Assignment/

│

├── .gitignore

├── README.md

├── src/

│   └── HelloWorld.java

├── notes/

│   └── git-notes.md

└── repository-basics/

&#x20;   └── index.txt

```



\## 3. Technologies Used



\- Java

\- Git

\- GitHub

\- Git Bash

\- Notepad



\## 4. How to Run the Java Program



\### Prerequisites



\- Install Java JDK.

\- Install Git.

\- Clone or download the repository.



\### Compile the program



```bash

javac src/HelloWorld.java

```



\### Execute the program



```bash

java -cp src HelloWorld

```



\### Expected Output



```text

Hello, World!

Welcome to Git and GitHub!

This is my Week 1 Final Test Project.

```



\## 5. Git Commands Used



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



\## 6. Branching and Merging



Git branches allow developers to work on separate features independently.



A feature branch can be created using:



```bash

git switch -c feature-branch

```



After completing the changes, merge the feature branch into the main development branch:



```bash

git switch main

git merge feature-branch

```



\## 7. Merge Conflict Resolution



A merge conflict occurs when Git cannot automatically combine changes made to the same part of a file.



To resolve a conflict:



1\. Open the conflicted file.

2\. Review both versions.

3\. Keep the required changes.

4\. Remove conflict markers.

5\. Stage the resolved file.

6\. Commit the resolution.



\## 8. Remote Repository



The project is maintained using Git and GitHub.



Remote repository:



https://github.com/exelynt-learning-platform/java-programming-assignment-41383-vaishnavi



\## 9. Commit History



The following command displays the commit history and branch relationships:



```bash

git log --oneline --graph --all

```



The actual commit history will be added after completing the Git workflow.



\## 10. Conclusion



This project provides practical experience with Java programming, version control, Git commands, repository management, branching, merging, conflict resolution, and GitHub collaboration.



