## Basic knowledge of using git to contribute to this project

First thing first, get a copy of master branch:<br>
```bash
git clone --recursive https://github.com/Llama-Group/Project-Llama
```

Next time you update the master branch, don't clone it again, just:<br>
```bash
git pull --recurse-submodules
```
Beware: cd into the project folder before pull.

Before contributing to this project, a branch have to be created:<br>
```bash
git checkout -b [your_branch_name]
```

Branch naming guide:<br>
>Add prefix to your branch name, with category:<br><br>
Prefix list:<br>
* feature/
* fix/
* refactor/

Commit:
```bash
git commit -s
```
>Commit style guid:<br>
* [Title]
* [Blank line]
* [Detail]
* [Blank line]
* [Automatically added sign-off]

Issue:
Create on Github if you want to do something or want someone to do something.

Push:
```bash
git push origin [branch name]
```

Merge:
Merge master to your branch.
Merge your branch to master(which you might not have privilege to do so).