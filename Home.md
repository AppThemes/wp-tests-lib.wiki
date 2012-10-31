Initial set up:

```bash
git svn clone http://unit-test.svn.wordpress.org/trunk/includes wp-tests-lib

# set up author mapping from svn to github users
git clone git://gist.github.com/3989135.git wp-tests-lib-authors
cd wp-tests-lib
git config svn.authorsfile ../wp-tests-lib-authors/authors.txt

# push mirror up to github
git remote add origin git@github.com:scribu/wp-tests-lib.git
git push --mirror origin
```