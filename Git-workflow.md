# Git workflow

1. Create a new branch using the current "development" branch: `git checkout -b my_branch_name`

2. Write code, make changes etc.

3. Add all untracked files in the current repository to the commit: `git add .`

4. Add all modified files to the commit: `git add -u`

5. Create a commit to save your changes: `git commit -m 'My commit message!'`

6. Create several commits until your task is completed. NB: only commit working code!

7. Push your changes to the remote repository: `git push origin my_branch_name`

8. Create a pull request to merge your branch into the current "development" branch.

9. ???

10. PROFIT

# Additional information

[Online Git tutorial (rus.)](http://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5) _(Read the first 3 chapters to understand the basic workflow)_

[Git downloads](https://git-scm.com/downloads)