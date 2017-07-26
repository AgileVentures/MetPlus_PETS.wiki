***Note: The following assumes you have a ruby development environment setup on your local machine.***

### Project Requirements
- [GitHub Account](https://github.com)
- Git
- Ruby v2.3.3
- Rails 4.2.3

### Step 1: Fork the repository

Forking the project creates a copy of the code base which you can modify without affecting the main code base. Once you are satisfied with your changes, you can make a pull request to the main repository.

Visit the project homepage on GitHub
<https://github.com/AgileVentures/MetPlus_PETS>
Fork the project by clicking the Fork button on the top-right hand corner. 
Wait while the repository is being forked.
All done!

Now that you have a fork of the project, copy the URL for the repository (just below the sidebar on the right) and clone the project using Git:
```shell
$ cd to/some/directory
$ git clone https://github.com/<your-github-username>/MetPlus_PETS.git
```

You also need to configure remote to point to the main project repository in order to get latest updates. (This will be required at a later stage when submitting your features)

```shell
$ cd MetPlus_PETS
$ git remote add upstream https://github.com/AgileVentures/MetPlus_PETS.git
```

### Step 2: Install Project dependencies

```shell
$ bundle install --without production
```

### Step 3: Get "super secret" data

Sensitive or secret information (e.g. email server credentials) are maintained in this file:
```
config/application.yml
```
That file will not be present in the environment because it is not maintained in git and thus is not pulled down from github.  Contact one of the project members to get the contents of that file (for example via private message in Slack).

### Step 4: Update the database
``` shell
$ bundle exec rake db:migrate
$ bundle exec rake db:seed
```
See "Note" below regarding subsequent updates to the database.

### Step 5: Run the tests

```shell
$ bundle exec rspec
$ bundle exec rake cucumber
```
Discuss any errors with the team.

-**NOTE REGARDING FIREFOX FOR CUCUMBER TESTS**: You will need firefox version 46.x or below for cucumber tests to run successfully.   
-- Download FF46.0.1 and extract the compressed firefox to a directory of your choice.  Download for:  
 -    - [Linux](https://ftp.mozilla.org/pub/firefox/releases/46.0.1/linux-x86_64/en-GB/)  
 -    - [Mac](https://firefox.en.uptodown.com/mac/download/530283)  
 -  
 -- include an environment variable called `FIREFOX_BINARY_PATH` in your `.bashrc` file.  The environmental is the absolute path to the firefox executable:  
 -  
 -    `export FIREFOX_BINARY_PATH="/path/to/extracted/firefox"`  
 -  
 -- When you download FF, you may have to turn off auto-updates - that is, FF may be installed by default to automatically look for - and install - updates upon starting.  You can turn this off in FF preferences - select the option "Never check for updates (not recommended: security risk)".  Note also that you may have an issue with FF auto-updating its version when you start it - *before* you can turn off auto-update.  In this case, we have been able to defeat the auto-update by deleting or renaming the executable that performs the auto-update.  If you have this problem, contact the team and we will sort it out.  


**NOTE REGARDING TESTING JAVASCRIPT**: You will need to install chromedriver so that cucumber tests that use javascript can run successfully. 
- See https://sites.google.com/a/chromium.org/chromedriver/downloads

- Working in a Cloud9 environment
  - Here are a list of [commands](https://github.com/AgileVentures/MetPlus_tracker/blob/master/C9_setup.pdf) that can be used to configure the project
  - [This](https://www.youtube.com/watch?v=ZI87NCuyD_4&feature=youtu.be) is a video of a pair programming session focused on configuring the correct firefox version in a [Cloud9](https://c9.io) environment.

### Step 6. Start the server

```shell
$ bundle exec rails s
```

### Step 7.  Start the DelayedJob process

```
$ bundle exec rake jobs:work
```
(we use delayed_job gem for processing certain actions asynchronously - such as sending emails.  This process scans the associated DB table for jobs periodically and processes those jobs)

### Step 8. Get access to Waffle
We use waffle (from Github) for issues and story tracking.  To be added as a collaborator to waffle (so you can take ownership of a story, for example), please provide your Github user name to João Pereira on slack (joaopereira) and ask to be added as a collaborator.

### Notes
1. Updating the database - updates to the development DB (after the first described above) should be performed with this command:
```
rake db:drop db:migrate db:seed
```
This is because some of the migration files actually add records to the DB.  These need to be present for the seeding to work. (that is, `rake db:reset` will _not_ work because it does not actually run the migration files, but simply reloads the DB schema from db/schema.rb).

### Troubleshooting

You can find some solutions on [this page](https://github.com/AgileVentures/WebsiteOne/wiki/Development-environment-set-up)