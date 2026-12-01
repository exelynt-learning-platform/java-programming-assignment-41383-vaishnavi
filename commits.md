Tracking and Committing Changes in Git

1. Files Created
- about.txt – Contains my personal introduction.
- learning.txt – Contains my Git learning notes.

2. Git Commands Used
- git status – Checks the current status of the repository.
- git add filename – Stages changes before committing.
- git commit -m "message" – Saves staged changes with a meaningful message.
- git log --oneline – Displays commit history in a short format.

3. Meaningful Commit Messages
1. Add personal introduction file
2. Add Git learning notes
3. Update personal introduction

4. Commit History

Command used: git log --oneline

text
4ea1a5f Update personal introduction
5b26102 Add Git learning notes
52c6185 Add personal introduction file
186d3ab Complete the assignment
b0d4d2e Initial commit

 5. Two Common Beginner Mistakes

Mistake 1: Forgetting to stage files

Sometimes beginners run git commit without first running git add. As a result, their changes are not included in the commit.

Solution: Run git add filename before committing.

Mistake 2: Using unclear commit messages

Messages like "update" or "changes" do not explain what was modified.

Solution: Use meaningful messages such as "Add Git learning notes".

6. Conclusion

I learned how to check repository status, stage files, create commits with meaningful messages, and view commit history using Git.