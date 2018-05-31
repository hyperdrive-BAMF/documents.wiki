### Development Lifecycle
![Git Workflow](https://github.com/hyperdrive-BAMF/documents/blob/master/images/git-workflow.png?raw=true)

### Branches

**`master` branch** - The Golden Omega Branch, should not *EVER* get merged-into except by Pull Requests from the `development` branch.

**`development` branch** - _Potentially_ unstable work-ish-in-progress branch, should be relatively solid though because the `feature-<FEATURE NAME>` and `bug-<BUG NAME>` branches shouldn't get merged into `development` until they are complete.

**`feature-<FEATURE NAME>` branches** - Individual branches created off of 'development' to accomplish specific focused, and cohesive units of work for a specific feature (implementation ticket).

**`bug-<BUG NAME>` branches**- Individual branches created off of 'development' to squash a specific bug that has been introduced into the codebase.
