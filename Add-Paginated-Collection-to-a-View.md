The PETS pagination system is a modular and reusable library to adding AJAX-driven pagination to any view of a collection.  It uses the will_paginate gem, and it provides an improved user experience by using javascript to change the page div on the view as the user navigates from page to page (without the javascript mechanism, each pagination update would cause a complete page reload).

This description of how to incorporate this functionality to use the example of "all company jobs" view on the company person home page.  The primary files involved in this are:

1. app/assets/javascripts/pagination.js - you should be aware that this is where the "heavy lifting" occurs, but should not have to analyze or understand the code in detail.
2. app/views/company_people/home.html.haml - the view for the 'home' action of company_people_controller.rb
3. jobs_controller.rb - this contains the action that will respond to an XHR action and return a rendered view (div) of the requested page of the paginated collection
4. views/jobs/_list_all.html.haml - this renders a table with the jobs information.  It also sets up pagination for the jobs with the will_paginate method.
5. app/controllers/concerns/jobs_viewer.rb - this contains some helper functions for the jobs controller - especially a method to return a collection of jobs ready to be rendered in _list_all above.

The code in these files deliver pagination capability as described below.

### app/views/company_people/home.html.haml

The code of interest here is:

```
%h3 All #{@company.name} jobs
.pagination-div{id: "jobs-#{@job_type}",
                data: {url: list_jobs_path(@job_type)}}
```
This uses the standard class 'pagination-div' to mark this specific div as containing content to paginate.  The pagination JS code automatically find and enable this div for pagination because of this standard class. (you could use a specific ID as well, but that technique involves additional javascript code (you must provide) and is not described in this document).

The ID here (jobs-<job type>) does not need to be of any specific format or content but, of course, it needs to be unique on the page.

The custom data attribute ('url') is the path to the action that will be called via XHR and return an updated div, containing the next page of the collection to display.  

Note that this path must be the same path specified in the call to *will_paginate* (in the view).

### app/controllers/concerns/jobs_viewer.rb

This defines a "concern" for jobs display.  This is the complete code at the time of this writing:

```
module JobsViewer
  extend ActiveSupport::Concern

  def display_jobs job_type, per_page = 10
    case job_type
      when 'my-company-all'
        return Job.paginate(:page => params[:jobs_page], :per_page => per_page).find_by_company(pets_user.company)
    end
  end

  FIELDS_IN_JOB_TYPE = {
      'my-company-all': [:title, :updated_at, :poster, :num_applicants]
  }

  def job_fields job_type
    FIELDS_IN_JOB_TYPE[job_type.to_sym] || []
  end
end
```
The method *display_jobs* is used by the jobs controller to gather a collection of jobs to appear on the view (the *paginate* method - part of the will_paginate gem - will determine which set of jobs will be included in the next page to be displayed.  

Here, the class method *find_by_company* is used to gather the records from the DB.  In your implementation, you could use any class method that returns all or a subset of records from the DB in a consistent manner.

The method *job_fields* returns a list of symbols that represent the columns to be shown in the view for a particular type of jobs display.  Here, there is only one type - 'my-company-all' - but other types could be added in order to show different views of the jobs data and/or show different subsets of the jobs data.


