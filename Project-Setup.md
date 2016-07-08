***Note: The following assumes you have a ruby development environment setup on your local machine.***

### Project Requirements
- [GitHub Account](https://github.com)
- Git
- Ruby v2.2.0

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

### Step 3: Update the database
``` shell
$ bundle exec rake db:migrate
$ bundle exec rake db:seed
```
### Step 4: Run the tests

```shell
$ bundle exec rake spec
$ bundle exec rake cucumber
```

Discuss any errors with the team.

### Step 5. Start the server

```shell
$ bundle exec rails s
```

### Troubleshooting

You can find some solutions on [this page](https://github.com/AgileVentures/WebsiteOne/wiki/Development-environment-set-up)