Read [wiki][hunter-wiki] before making changes. Please send a patch as a pull request against the branch [develop][hunter-dev-branch]. After successfull build this branch will be merged to [master][hunter-master-branch]. Try to follow [this](https://github.com/ruslo/0/wiki/CMake) style guide.

Before making pull request:
* Minimum version of CMake for using Hunter is `3.0`. Please check that you're using no commands from newer versions (see [documentation for 3.0](http://www.cmake.org/cmake/help/v3.0/))
* Check that there is no tabs or trailing whitespaces
* Check there is a new line at end of file
* Set your copyrights
* Keep your summary short so `git log --pretty=oneline` will look good ([linux recommendation](http://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/Documentation/SubmittingPatches?id=HEAD#n655))

Keep your commits as trivial as possible, do not mix nonrelated changes in one commit. For example:
* Do not mix renaming of variable with changes in logic - make two commits:
 1. rename variable
 2. apply other changes
* Do not rename file and do change of it's internals - make two commits:
 1. rename file
 2. change internals
* Quite the same with big blocks of code. If block moves with a small change make two commits:
 1. move big block only
 2. change code in block

In short keep in mind that cosmetic/trivial changes is quite easy to review (unlike logic) but they can add additional mess.

Please note that when you're updating pull request (by doing `git push origin <branch-linked-to-pr>`) I'm **not** receiving any notifications! So when you're done just add "ping" note, like `@ruslo Updated!`.

### Vim hints

* [vimrc](https://github.com/ruslo/configs/blob/master/vim/vimrc)

Highlight tabs and trailing whitespaces:
```
highlight TabsAndTrailingSpaces ctermbg=red guibg=red
match TabsAndTrailingSpaces /\t\| \+$/
```

80 chars margin:
```
let &colorcolumn=join(range(81,9999),",")
```

### See also

* [GitHub collaborating](https://help.github.com/categories/collaborating/)
* [Git: contributing to a project](http://git-scm.com/book/en/v1/Distributed-Git-Contributing-to-a-Project)

[hunter-wiki]: https://github.com/ruslo/hunter/wiki
[hunter-master-branch]: https://github.com/ruslo/hunter/tree/master
[hunter-dev-branch]: https://github.com/ruslo/hunter/tree/develop