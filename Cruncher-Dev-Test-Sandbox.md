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

```
job_stars = [3.1, 2.4, 4.2, 3.8, 4.7]
job_stars += job_stars

jobs = {}

if id.between? 1, 10
  10.times do |n|
    job = Job.find n+1
    jobs.add_job!(job.id, stars: (n+1).to_f/2) if job
  end
else if id % 5 != 0
  (id-2..id+2).each do |job_id|
    job = Job.find job_id
    jobs.add_job!(job_id, stars: job_stars[job_id-id+2]) if job
  end
end
```



load résumés with seed data ....




