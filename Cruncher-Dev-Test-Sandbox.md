## Authentication
Perform same authentication as in production.

## Résumé Operations
### Upload Résumé
Allow résumé upload as in production.

### Download Résumé
Allow résumé download as in production.

### Match Résumés with job identifier
.... canned responses

## Job Operations
### Match jobs with résumé
Logic:
  * For first 10 résumés (IDs), match with 10 jobs
  * For every 5th job (after first 10), match with zero jobs
  * Otherwise, match résumé with 5 jobs

This logic is outlined below in Ruby.
```
job_stars = [3.1, 2.4, 4.2, 3.8, 4.7]
job_stars += job_stars

jobs = {matcher1: []}

if id.between? 1, 10
  10.times do |n|
    job = Job.find n+1
    jobs[:matcher1] << {'jobId'=>job.id.to_s, 'stars'=>job_stars[job.id].to_s} if job
  end
else if id % 5 != 0
  (id..id+4).each do |job_id|
    job = Job.find job_id
    jobs[:matcher1] << {'jobId'=>job_id.to_s, 'stars'=>job_stars[job_id-id].to_s} if job
  end
end
```

