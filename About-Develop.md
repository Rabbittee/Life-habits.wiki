# develop flow

## node version
< v.14.18.1

## .env file
in developing, need to add `.env.local` and put `REACT_APP_CLIENT_ID` in this file

CLIENT_ID is your imgur client id

## create the new branch
1. switch to `dev` branch
2. pull the new data
> 2022/05/09 update
~3. `git checkout -b branchName`~

3. `git checkout -b <branch-type>/<author>--<branch-name>`
> example: feature/P--add-header-nav

> example: feature/5--add-home-page

## merge
1. create a PR to merge into `dev` branch
2. if `dev` branch is working
3. merge `dev` into `main`

## deploy
1. vercel
2. github-page

## references
- about git branch name:
  - [git -- repo、branch和tag取名建議和注意事項 - 怎麼取名比較不會有問題
](https://blog.alantsai.net/posts/2017/09/git-naming-for-repo-tag-and-branch-best-practice)
  - [Git Branching Naming Convention: Best Practices](https://codingsight.com/git-branching-naming-convention-best-practices/)