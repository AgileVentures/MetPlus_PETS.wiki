We will be implementing capability in PETS that allows employers (company people) to find job seekers, review their credentials and contact job seekers (and/or the job seeker's job developer).

The job seeker (JS) needs to be able to specify if they want to be visible to employers, and exactly what aspects of their information are to be made visible.

For example, a JS who currently is employed, and is looking for another job, may want their skills, job category, location etc. to be visible to potential employers - but not want their name to be visible.

We need to discuss this with the client, design an approach and then reach final consensus and approval before proceeding.

Aspects:
  - Allow a job developer to submit a job application on behalf of a job seeker?
  - Allow an employer to contact job seeker directly? (via visibility of email, phone number, other contact info to be added later)
  - An employer will be able to search for job seekers (front end, DB search - skills, location, job category, etc.).  Can that employer view résumés of job seekers included in the search results?
    - Note: we will probably always allow an employer to contact the *job developer* assigned to the job seeker, and express interest in learning more about the job seeker
  - An employer will be able to match a job against résumés (back end, cruncher).  Can that employer view résumés of job seekers included in the match results?
    - Note: we will probably always allow an employer to contact the *job developer* assigned to the job seeker, and express interest in learning more about the job seeker