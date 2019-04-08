The `modules` directory has been implemented as a `git subtree` structure. In order to work with these subdirectories, whose histories derive from independent git repositories, use the following commands:

```sh
# Add a remote repository
git remote add primo-explore-custom-login https://github.com/NYULibraries/primo-explore-custom-login

# Pull changes from the remote repository into this one.
# the 'squash' option pulls all remote commits as a single commit
git subtree pull --squash --prefix=modules/primo-explore-custom-login/ primo-explore-custom-login master
```

The purpose of this strategy is so that end-to-end testing can still be implemented for changes to our module dependencies that have still not been published to NPM. This repository handles those end-to-end tests, while the module repositories themselves will be responsible for unit-testing.