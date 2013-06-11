Valama uses gettext as localization system. See also the [GNU gettext manual](http://www.gnu.org/software/gettext/manual/gettext.html).

If you don't want to create a Github account to submit or update translations you are welcome to send an mail to one of the [authors](https://github.com/Valama/valama/blob/master/AUTHORS) (preferrable with an git-format patch).

### Submit new translations ###

 1. Checkout the source code and change into `po/` directory.
 2. Create new messages catalog (where `cc_CC` is the target locale you want to translate, e.g. `en` or `en_GB`). Requires gettext to be installed.
```
msginit -l cc_CC
```
 3. Translate msgid strings to msgstr strings in the newly created `cc_CC.po` file.
 4. Add your translation file to git, commit and make a pull request. (You have to push it to your own repository first, so you might want to fork Valama. Otherwise you also can submit a git-format patch.)

### Update existing translations ###

 1. Checkout the source code and change into `po/` directory.
 2. Update the messages catalog (where `cc_CC` is the target locale you want to translate, e.g. `en` or `en_GB`). Requires gettext to be installed.
```
msgmerge --update --backup=none cc_CC valama.pot
```
 3. Translate msgid strings to msgstr strings in the updated `cc_CC.po` file. Remove all fuzzies and commented lines at the end.
 4. Add your changed translation file to the git index, commit and make a pull request. (You have to push it to your own repository first, so you might want to fork Valama. Otherwise you also can submit a git-format patch.)

## Tips ##
### Update the catalog template ###
To update the `valama.pot` file run cmake with the `pot` target.
```
mkdir build
cd build
cmake ..
make pot
```

### The context of some strings is not clear ###
If translation of some strings is difficult because the context is not obvious you are welcome to comment in the [valma.pot](https://github.com/Valama/valama/blob/master/po/valama.pot) file directly using the Github infile comment feature. We will then add a gettext comment to make the string easier to translate.


### Some base strings are wrong ###
If some base strings are misspelled or grammatically wrong or simply doesn't make any sense, please report this issue or make a pull request.


### WT?#)%@*$@#!* ????? ###
Ask the [authors](https://github.com/Valama/valama/blob/master/AUTHORS).