# Required Functionality
* Must track module and module DB-structure versions
    * Must allow multi-version upgrades
    * May track DB and module versions separately (a DB update may require no module change and vice versa). Module version to be assumed to be DB version otherwise
* Should allow each module to run separate pre-update/install, update/install and post-update/install tasks. 
* At least update/install actions must be covered
* Should allow to define rollback tasks
* Should allow to include module dependencies
    * Could allow different level of dependencies (required / recommended / optional dependencies)
    * Additional module requirements
    * Additional PHP module requirements
    * Additional core requirements
* Should run environment check before start. Could include:
    * Check for free disk space (required space for update determined on DB size)
    * LS state (locked for modifications)
* _Could_ also offer automatic fetching of update files or dependencies

# Required Properties
* Module / DB versioning
* Install / Update behaviour definition
* Dependency definition

# Rough implementation idea:
* Create class for module management. Include functionality for:
  * State check
  * Dependency check
  * Install/Update actions
* Consolidate existing functionality (mostly from `modules/install`) to class
* Implement fields & functionality for versioning and dependency management
* Implement update/install tasks where/when needed
* Add versioning to dev guidelines (rough idea: Backward-breaking change -> Major version increase, otherwise increase minor version on change requiring update)
* Add helper functions to users (e.g. mark module for upgrade and notify admins if version in XML is higher than version set in DB. Force upgrade if major version increase)
* Replace existing checks for existence bit-by-bit