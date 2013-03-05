To mirror the commits made to the SVN repo on wordpress.org, a tool called git-svn is used.

### Initial set up

This is what you do the first time you create the mirror:

```bash
# get author mapping from svn to github users
git clone git://gist.github.com/3989135.git wp-tests-lib-authors

# get commits from svn
mkdir wp-tests-lib && cd wp-tests-lib
git svn init http://unit-test.svn.wordpress.org/trunk/includes
git config svn.authorsfile ../wp-tests-lib-authors/authors.txt

# push mirror up to github
git remote add origin git@github.com:AppThemes/wp-tests-lib.git
git push --mirror -u origin master
```

### Updating the mirror

```bash
# fetch new commits from svn
git svn rebase

# push them to github
git push --mirror git@github.com:AppThemes/wp-tests-lib.git
```