To mirror the commits made to the SVN repo on wordpress.org, a tool called git-svn is used.

### Initial set up

```bash
# get author mapping from svn to github users
git clone git://gist.github.com/3989135.git wp-tests-lib-authors

# get commits from svn
mkdir wp-tests-lib && cd wp-tests-lib
git svn init http://unit-test.svn.wordpress.org/trunk/includes
git config svn.authorsfile ../wp-tests-lib-authors/authors.txt

# push mirror up to github
git push --mirror git@github.com:scribu/wp-tests-lib.git
```