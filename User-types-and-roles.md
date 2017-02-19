As described in the on the [on boarding page](https://github.com/AgileVentures/MetPlus_PETS/wiki/Onboarding-new-team-members#system-overview), there are three types of users: JobSeeker, AgencyPerson and CompanyPerson.  These correspond to specific AR models.  Each of these types also inherit attributes from a User model.

This structure can be seen in this [ERD](https://github.com/AgileVentures/MetPlus_tracker/blob/master/metsplus_postgres_altdesign.png).

Note that the User model is being used in a multi-table inheritance structure, which is made possible by the [active_record-acts-as gem](https://github.com/hzamani/active_record-acts_as).