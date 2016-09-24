# Authentication
Perform same authentication as in production.

# Résumé Operations
## Upload Résumé
Allow résumé upload as in production.

## Download Résumé
Allow résumé upload as in production.

## Match Résumés with job identifier
.... canned responses

# Job Operations
## Match jobs with résumé

id == 1 through 10
  up to 10 matches (starting with job_id = id, monotonically increasing)
  stars = ...
else
  id % 3 == 0
    job_ids = id-3, id-2, id-1, id, id+1, id+2, id+3
    stars = ...
  id % 5 == 0
    no matches
  else
    job_ids = id-2, id-1, id, id+1, id+2
    stars = ...

if id.between? 1, 10
  job = Job.find n
  jobs.add_job!(job.id, stars: (n+1).to_f/2) if job
else if id % 5 != 0
  (id-2..id+2).each do |job_id|
    job = Job.find job_id
    jobs.add_job!(job_id, stars: (job_id).to_f/2) if job
  end
end
  



load résumés with seed data ....




