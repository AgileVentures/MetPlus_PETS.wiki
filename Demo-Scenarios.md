Demo scenarios for demonstrating PETS features are defined here.  These can be used as demos for many purposes, such as training and end-user or orienting a new development team member.

General items to be aware of:

1. Some demos may require one or more other demo scenarios to have been completed before running the demo.  For instance, a demo that assumes a Job Seeker account is in the DB may require that another demo - which creates the Job Seeker account - is run first.  The table below indicates any such pre-requisites.
2. The demos assume that the DB has been seeded with data from db/seeds.rb.  That seed file creates baseline data records and also a default agency admin account (used for some of the demos).
3. The seeded data includes a number of accounts that can be used to login to the system with various roles.  These credentials are listed [here](https://github.com/AgileVentures/MetPlus_PETS/wiki/Onboarding-new-team-members#seeded-login-accounts).
seeds data
login credentials link
email used for user credentials - should be an email account accessible to you, and each type of user you create has to have a unique email address.  Gmail is particularly good for this purpose, since Gmail allows you to [add unique identifies](https://gmail.googleblog.com/2008/03/2-hidden-ways-to-get-more-from-your.html) to your gmail address and the email will stop be delivered.
only do these demos in our own environment
see login credentials here .....