# Required Functionality
* Must track module and module DB-structure versions
    * Must allow multi-version upgrades
    * Must track DB and module versions separately (a DB update may require no module change and vice versa)
* Must allow each module to run separate pre-update, update and post-update tasks
* Should allow to define rollback tasks
* Should allow to include module dependencies
    * Could allow different level of dependencies (required / recommended / optional dependencies)

# Required Properties