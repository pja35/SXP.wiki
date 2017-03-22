# Git helper

Here are reported some basic git commands and advices you might need to deal with **SXP** project. A more complete guide can be found [here]( https://git-scm.com/doc ).

## Create a fork of official SXP repository

Official **SXP** repository is located [here]( https://github.com/pja35/SXP ). To fork the repository into your own GitHub workspace, just use the *Fork* button at the top right corner.

## Clone your repository locally on your computer.
```
$ git clone https://github.com/yourusername/SXP the_local_SXP_directory
```
By default the clone is made in a new *SXP* directory.

## Branching
### Display all project branches:
```
$ git branch -a
```
### Create a new branch
```
$ git branch <mybranch>
```
### Delete a branch
```
$ git branch -d <mybranch>
```
### Switching to your branch
```
$ git checkout <mybranch>
```
### Push your branch to GitHub repository (first time)
```
$ git push -u origin <mybranch>
```
### Merge your branch into master
```
$ git checkout master

$ git merge <mybranch>
```
