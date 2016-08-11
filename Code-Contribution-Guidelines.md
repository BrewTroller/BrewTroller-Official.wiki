In order to ensure that the BrewTroller firmware project's code base remains manageable and community code contributions are integrated upstream as quickly and efficiently as possible there are a few guidelines we ask that you follow when contributing code.

## Pull Requests
All code contributed to the main BrewTroller repository should be packaged as a github pull request. We believe that packaging all code contributions (even the contributions from the project maintainers) as pull requests ensures that *all* code changes are easy to review to ensure they meets the goals and coding standards set out for the project, as well as provides an easily accessible public forum to discuss a group of code changes. Using pull requests to manage all code changes also allows us to leverage Continuous Integration, helping to ensure that the code in the official BrewTroller firmware repository is always in a cohesive and stable state.

We ask that all pull requests be targeted to either the develop branch or a development branch for a specific version, and not the Master branch. The exception to this is bug fix pull requests; bugs that need to be fixed in the current stable release of the BrewTroller firmware should have their pull requests target the Master branch.


### Pull request content
In order to avoid large conflicts between a pull request and its target code branch, we ask that a pull request contain a small incremental change. We find that long-term branches, or large code changes, tend to be time consuming to review, and can take a long time to resolve merge conflicts with the target branch when changes have occurred in the mainline code on the same pieces of code. Instead, its preferred to break up a large set of changes into a collection of pull requests that contain the smallest amount of code that is feasible. This means that a pull request may only contain a portion of the changes necessary to implement a larger development goal, and that's OK!

