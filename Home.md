Welcome to the cppRouting wiki!

## Github actions

The CI functionality is provided by Github actions. There are some community provided [R specific actions](https://github.com/r-lib/actions).

Currently, only master and any PR proposing to merge with master trigger an action.

## Lint

Currently, only the R code is linted by a github action.
1. Use a github action to checkout the code: actions/checkout@v2
2. Use an r action to set up R: r-lib/actions/setup-r@v1
3. I need to install two ubuntu packages `libcurl4-openssl-dev` `libgit2-dev` beyond what is available in the standard R setup.
4. There is then a three step routine, query (R) packages, cache (R) packages and install packages
5. Finally, the linter is run.

## R CMD check

Similarly:
1. Use a github action to checkout the code: actions/checkout@v2
2. Use an R action to set up R: r-lib/actions/setup-r@v1
3. Install ubuntu packages `libcurl4-openssl-dev` and `libgit2-dev`.
4. There is a one step routine, install packages
5. Run R CMD check from R via `rcmdcheck` (an r-lib package)

