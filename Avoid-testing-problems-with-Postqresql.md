This is an overview of "lessons learned" when we converted our dev and test DB from sqlite3 to postgresql (April, 2017).  These provide lessons in how to avoid certain problems when testing against postgresql.  These problems arose, generally, from the 1) sqlite3 does not impose some DB constraints, and 

1. Do not assume any specific ordering when fetching unordered collections.

   sqlite3 seems to provide unordered records in a specific order (ascending ID) every time, whereas postgresql does not (Rails does not guarantee any specific order when fetching unordered collections of records).

 