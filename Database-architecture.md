# Events
Contains data about events: name, price, date when it was created.

# Users
All registred users in system.

# Pays
All user payment actions on events.
Each row show one action for some user and some event - participating (credit) or payment (debit).

# Debts (View)
Show actual users debts on events. Contains: 
- event: name, price, date 
- user: name, debt

debt - is sum of credits and debits in pays table.