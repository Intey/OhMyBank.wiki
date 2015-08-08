# Events
Contains data about events: name, price, date when it was created.

# Users
All registred users in system.

# Pays
All user payment actions on events.
Each row show one action for some user and some event - participating (credit) or payment (debit).
Rows, with positive credit means that user participate event. With positive debit - user pay.

# New participants 
Table for 3step-event-adding functional. When user clicks 'participate' on not started event, he get on this table. Afted starting events, system calculate party-pays for all links from this table and move(remove from there) it to pays.

# Debts (View)
Show actual users debts on events. Contains: 
- event: name, price, date 
- user: name, debt

debt - is sum of credits and debits in pays table.

# Stakes (View)
View, that accumulate data about each user-event link. This view show all exists event, and each event may have participant. 
For example, if 2 users participate in one event, this view return 2 rows with same event for each user that participate it.

# Summary (View)
Collect data about summary debits, credits from each user on each event. Like pays, but displays sum of debit and credit.

