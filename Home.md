```bash
git checkout master
git pull

git remote add upstream https://github.com/plumed/plumed2 # one time event

git fetch upstream
git pull upstream master
git merge upstream/master
git checkout cutoff_cosinus
git merge upstream/master
git diff master cutoff_cosinus
git push
```