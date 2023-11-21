# Requirements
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
   * `ExternalInclusion` - If external functionality / data transfer is included
   * `ExternalURL`- Link to the related Data Privacy Statement
   * this should also detail if consent needs to be given with a related text
## Exposure of standardized interfaces for data privacy operations
* E.g. create interface definition that must be implemented for a module to be accepted (or create warnings otherwise)
    * `getUserInfo($userid)`
    * `deleteUserInfo($userid)`
    * `getUserConsent($userid, $usage, $text)`
