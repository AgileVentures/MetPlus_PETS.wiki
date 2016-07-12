This is an outline of useful material to review with a new team member.

## Project Overview
* Client: MET|PLUS jobs agency, Detroit, non-profit
* Client (Chet) is tech-savvy and wants a lot of features, but is also patient with us and understands that most of us on the team are learning and doing this for the first time
	
## System Overview
* Purpose of SaaS app
  * Agency people can manage many activites associated with helping job seekers and companies find each other 
  * Job Seeker can:
    1. Register
    1. See and apply to Jobs
    1. Get linked to a Job Developer
    1. Get linked to a Case Manager
  * User roles
    * Agency People roles
      1. Job Developer
      1. Case Manager
      1. Agency Admin
    * Company People roles
      1. Company Contact (e.g., HR person)
      1. Company Admin
    * Job seekers
	
## System Architecture
  * http://www.agileventures.org/projects/metplus/documents/project-overview-c040cc60-ceb3-4da0-b88e-50eec728aa17
  * Significant gems / services
    * jquery-rails (we use jQuery for javascript)
    * devise (user registration and authentication)
    * will_paginate (tables are paginated with this gem and homegrown javascript mechanism)
    * pundit (user authorization - very limited implementation to-date)
    * active_record-acts_as  (allows use of 'User' model as inherited model for parent models) e.g. AgencyPerson, CompanyPerson, JobSeeker models all inherit from User model
    * cocoon (easily manage multiple associated records in forms (for associations that include 'accepts_nested_attributes_for'
    * ransack (job search)
    * pusher (Ruby interface to Pusher service)
    * Pusher.com (publish/subscribe service - same functionality as "ActionCable" in Rails 5) ( https://pusher.com )
	
## Environments
  * Github
    * Code repo ( https://github.com/AgileVentures/MetPlus_PETS )
    * Tracker repo (issues, plus ERD) ( https://github.com/AgileVentures/MetPlus_tracker )
      * Usually viewed via Waffle ( https://waffle.io/AgileVentures/MetPlus_tracker )
    * http://pets-dev.herokuapp.com - updated after each merged pull request (PR)
    * http://pets-master.herokuapp.com - updated every two weeks after client meeting

## Status
  * MVP features:  http://www.agileventures.org/projects/metplus/documents/mvp-planning
    * See linked google sheet for status

## Demos
  * https://github.com/AgileVentures/MetPlus_PETS/wiki/PETS-Demos

## Standing up the dev environment
  * https://github.com/AgileVentures/MetPlus_PETS/wiki/Project-Setup

## Team process
  * Scrum meeting every weekday, 5:15 PM EST
  * Slack channels
    * #metplus
    * #metplus-notify
    * #general - scrum/standup notifications
    * #standup_notifications - scrum/standup notifications
  * PP as needed (someone is stuck, needs more orientation, etc.)
  * Client meeting every two weeks - Fridays, 5:30 PM
		
## Seeded login accounts
	
| Role | Email | Password |
| --- | --- | --- |
| Agency Admin | pets_admin@metplus.org | qwerty123
| Job Developer | jane@metplus.org | qwerty123
| Case Manager | kevin@metplus.org | qwerty123
| Job Developer and Case Manager | chet@metplus.org | qwerty123
| Company Admin (Widgets Inc.) | hr@widgets.com | qwerty123
| Company Contact (Widgets Inc.) | finance@widgets.com | qwerty123
| Job Seeker | tom@gmail.com | qwerty123
