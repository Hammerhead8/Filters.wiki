The following guidelines should be followed for helpful commits.

# Commit changed files together
Because of how the project is setup right now, this isn't very difficult. If you make a change in filters.h that also requires changing something in filters.cpp, make sure to commit both files together. On the other hand, if an algorithm is modified in filters.cpp and only some cleanup was done in filters.h, then they should be committed separately.  This ties in with the next rule.

# Only change one thing at a time
Make sure that each commit only includes one change at a time. This helps prevent confusion about what was changed in regards to actual functional changes and simple code cleanup. Doing this also makes the next rule easier to follow.

# Make the commit messages helpful
Because commit messages are the first thing people will look at, it is important to make your commit message useful while also remaining as brief as possible. The point is to explain what was changed as clearly as possible without explaining something that can be found by simply reading the code.

In addition to this, the following prefixes should be used for every commit message:
* :bug: ```:bug:``` Bugfix
* :sparkles: ```:sparkle:``` New features
* :wrench: ```:wrench:``` Internal changes (i.e., algorithms) that don't change the programming interface
* :books: ```:books:``` Documentation changes
* :triangular_ruler: ```:triangular_ruler:``` Code cleanup