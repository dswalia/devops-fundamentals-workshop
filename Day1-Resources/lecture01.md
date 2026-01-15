# Version control with Git

> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.
https://git-scm.com/

## Terms to know
- versioning servers, git providers, e,g, GitLab, GitHub, Gitea ...
- repository (repo)
- feature branch (workflow pattern)
  * https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project
- puĺl request (PR), merge request

## Github Authentication
- Connect with SSH
  * https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh
- Connect with HTTPS using PAT
  * https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token

## Required git commands

```
git init
git clone

git branch
git checkout
git switch
git status

git config --local --list
git config --local --add user.email
git config --local --add user.name

git status
git add
git commit
git push
```

## References
- "Pro Git" by Scott Chacon and Ben Straub
  * https://git-scm.com/book/en/v2

- For those that are already familiar with Python and like to better understand how git is implemented and how its concepts are put into action see
  * https://www.leshenko.net/p/ugit

- For those that learn by playing try the git game, see
  * https://github.com/Gazler/githug
