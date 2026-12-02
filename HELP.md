\# HELP - Git and GitHub Workflow



\## 1. Git Configuration

Configure your username and email:



```bash

git config --global user.name "Your Name"

git config --global user.email "Your Email"

```



\## 2. Create a Repository

```bash

git init

```



\## 3. Check Repository Status

```bash

git status

```



\## 4. Add Files to Staging Area

```bash

git add .

```



\## 5. Commit Changes

```bash

git commit -m "Commit message"

```



\## 6. Create and Switch Branches

```bash

git branch branch-name

git checkout branch-name

```



\## 7. Merge Branches

```bash

git checkout master

git merge branch-name

```



\## 8. Connect GitHub Remote Repository

```bash

git remote add origin repository-url

```



\## 9. Push Changes to GitHub

```bash

git push -u origin master

```



\## 10. Pull Changes

```bash

git pull origin master

```



\## 11. View Commit History

```bash

git log --oneline --all --graph

```



\## 12. Verify Remote Repository

```bash

git remote -v

```



\## Conclusion

Git is used for version control and GitHub is used to host remote repositories and collaborate with other developers.

