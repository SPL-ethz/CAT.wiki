If you have local(, not committed) changes and want to get rid of them (maybe you were just trying something) by overwriting them with the remote version of the same branch, an easy way is the following

open gitk (e.g. from git bash: "git gui" --> show all branches)

right click on the remote version of the branch --> "reset master to here" --> "hard"

et voila!