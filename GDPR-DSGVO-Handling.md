# Requirements
## Generic
* Ensure that storage of personal data starts when consent is given or usage is required to provide functionality
* Ensure that data usage is the minimum required to provide functionality
## Functionality-to-be-implemented:
* Ability to export / display all user related information
* Ability to list usage of user data across enabled modules in user-understandable terms
* Ability to get and track user consent for usages not covered by basic service privisioning
* Ability to delete user information across all modules - active or not

# Proposal for implementation
## Provisioning of usage information per module
* Add additional file to current mod `.xml`files that details what user information is used for what. Information to be stored could be:
   * `DataElement` - What personal information is stored / processed
   * `Usage` - For what is it being used
   * `ConsentRequired` - Is it needed to be confirmed by the user first?
   * `ConsentText` - What should be displayed to the user for confirmation?
   * `ExternalName`- Name of the external functionality used
   * `ExternalInclusion` - If external functionality / data transfer is included
   * `ExternalURL`- Link to the related Data Privacy Statement

## Exposure of standardized interfaces for data privacy operations
* E.g. create interface definition that must be implemented for a module to be accepted (or create warnings otherwise)
    * `getUserInfo($userid)`
    * `deleteUserInfo($userid)`
    * `checkConsentState($userid,$module,$usage)`
    * `getUserConsent($userid, $module, $usage, $text)`
* Add functionality to show the dreaded cookie-banner, just function-specific
* Add functions that allow operations needed with the interface provided above, e.g.
    * `ShowGDPRSummary`- Display a summary of all uses of personal information with the modules and the state of consent
    * `ShowUserInfo` - Display an (exportable) overview of stored user information and external provides that were included / used
    * `WipeUserInfo` - Trigger deletion functionality for all modules (even if disabled) after prior confirmation