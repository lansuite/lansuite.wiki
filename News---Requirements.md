## Proposed Functionality

* Preview function (FCKeditor is nice, but not true WYSIWYG)
* Template functionality
* Text variables with auto-replacement (User details, Birthdays)
* Tagging (e.g. Lan, games, general, etc.)
* Definition of additional visibility dependencies.
  * provide basic logical functionality with access to LS data, for example...
  * IF user.birthday IS TODAY THEN show some birthda news
  * IF user IS IN GROUP VIP THEN show more details
  * IF user HAS NOT paid THEN remind him
  * This could also be applied to text replacements...

## Required Properties

* Timed release (visible from when to when)
* category 'Internet' / 'Intranet'/ 'both(default)': News are filtered, dependent whether LS is in Web- or LAN- mode.
* ~'Draft' - if News is marked as 'Draft', it's only visible to admins~ New proposal: Set visibility for user level (everyone, User, Admin, Superadmin)
* Editor changeable
* Post time editable
* Either complete removal of Prio/top fields or configurable auto-unset (e.g. only top news for three days)
* Possibility to use tabs or collapsible header items (with defined visibility)

