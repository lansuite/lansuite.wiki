# Required Functionality
* Must allow transfer of an amount between user and hosting organisation
    * Payments must be possible both bound to an usage (with a reference) and could be possible without 
    * Could allow transfer between users (Could be useful in clans or for a controlled flea-marked during the event)
    * Should also allow recording of expenses of administrators of the hosting organisation
* Must have administrative functions 
    * Must offer functionality to roll back or edit transactions
    * Must allow users to show their transactions and current balance
    * Must allow administrators to see all transactions
* Could include functionality for the hosting organisation
    * Tracking of income and expenses
    * Ticket price calculation based on history
    * Ticket sale prediction based on history
# Required Properties
* Must ensure that all transactions are atomic
* Must ensure that all transactions are recorded
    * Must be able to record a usage reference, so that a transaction can be traced back to e.g. the food / item order
    * Must be able to record a payment reference, so that money transfers can be traced back, especially if payment providers are used (e.g. PayPal)
* Must offer an easy way to integrate payment providers
    * Changes to the payment providers should not require modifications in other modules
* Should integrate at least handling of wire transfers and cash payment
* Must have an interface for other modules to trigger an transaction and to check the status
* Must be able to handle different currencies
    * Must allow to configure a system-wide currency
    * Should allow different value separators
    * Could allow multiple currencies

