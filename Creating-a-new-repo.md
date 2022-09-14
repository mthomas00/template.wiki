GitHub has [problems](https://github.com/JMSLab/Template/issues/45) handling lfs files when creating a new template. As a result, the "Use as template" button and related methods cause errors.

The following method appears to work, which is partially based on this stackoverflow [post](https://stackoverflow.com/questions/10963878/how-do-you-fork-your-own-repository-on-github/43576472#43576472)

```
git clone https://github.com/userName/Repo New_Repo
cd New_Repo
git remote set-url origin https://github.com/userName/New_Repo
git remote add upstream https://github.com/userName/Repo
```

Go to GitHub and create a new, empty repository called New_Repo. Then enter:

```
git push origin master
git push --all
```
This retains the repo history and uploads the lfs files.

