# Command line instructions

## Git global setup
```
git config --global user.name "Filip Vanden Eynde"
git config --global user.email "filip.vandeneynde.987@infrabel.be"
```

## Create a new repository
```
git clone git@git:EXM987/poc-upmvizi-frontend.git
cd poc-upmvizi-frontend
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master
```

## Existing folder

```
cd existing_folder
git init
git remote add origin git@git:EXM987/poc-upmvizi-frontend.git
git add .
git commit -m "Initial commit"
git push -u origin master
```

## Existing Git repository

```
cd existing_repo
git remote rename origin old-origin
git remote add origin git@git:EXM987/poc-upmvizi-frontend.git
git push -u origin --all
git push -u origin --tags
```