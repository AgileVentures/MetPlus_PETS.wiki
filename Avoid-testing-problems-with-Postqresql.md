This is an overview of "lessons learned" when we converted our dev and test DB from sqlite3 to postgresql (April, 2017).  These provide lessons in how to avoid certain problems when testing against postgresql.  These problems arose, generally, from the fact that sqlite3 - not being a robust DB - lets is get away with sloppy testing practices that postgresql does not. 

### Do not index foreign keys (for `belongs_to` association) if the other side of the association uses `dependent: destroy`

For example:

```
class JobSeeker < ActiveRecord::Base
  has_many :resumes, dependent: :destroy
```
```
class Resume < ActiveRecord::Base
  belongs_to :job_seeker
```

Assume the migration feel that creates the `resumes` table contains this:
```
t.references :job_seeker, index: true, foreign_key: true
```
This imposes a "foreign key constraint" on the resumes table - in effect, it will (or should) not allow a record to be deleted if the corresponding record for the foreign key exists (in other words, a resume record cannot be deleted if the owning job seeker record still exists).

However, the `dependent:destroy` modifier for JobSeeker will result in an attempt to destroy the corresponding resume records when an attempt to destroy the JobSeeker record occurs.

_This will succeed in sqlite3, but will (correctly) fail in postgresql._ 

This was the source of some problems with postgresql in production.

**NOTE**: For testing purposes you may want to destroy a parent object _without_ also destroying an associated (owned) object (of course this is rare and may indicate an unneeded test - but for the sake of argument lets assume this).  In this case, use `delete` instead of `destroy` on the parent object, that is:

```
job_seeker.delete # use 'delete' to prevent destroying associated objects
```

### Do not assume any specific ordering when fetching unordered collections.

sqlite3 seems to provide unordered records in a specific order (ascending ID) every time, whereas postgresql does not (Rails does not guarantee any specific order when fetching unordered collections of records).

For instance, this code tests that job seekers assigned to a job developer are assigned to an instance variable in the controller action:

```
it 'assigns job seekers to the job developer' do
  patch :update, id: jd_person, agency_person: person_hash
  expect(assigns(:agency_person).as_jd_job_seeker_ids)
    .to eq [job_seeker.id, adam.id]
end
```

The action is not fetching the records in any order, yet the test assumes a fixed ordering every time.

Instead, this test the same assignment but does not assume any ordering in the fetched records:

```
it 'assigns job seekers to the job developer' do
  patch :update, id: jd_person, agency_person: person_hash
  expect(assigns(:agency_person).as_jd_job_seeker_ids)
    .to contain_exactly(job_seeker.id, adam.id)
end
```

Here is another example using a JSON structure:

#### Do not do this:
```
expect(JSON.parse(subject.body))
  .to eq('results' =>
              [
                { 'id' => @jd1.id,
                  'text' => @jd1.full_name },
                { 'id' => @jd2.id,
                  'text' => @jd2.full_name },
                { 'id' => @jd3.id,
                  'text' => @jd3.full_name },
                { 'id' => @jd4.id,
                  'text' => @jd4.full_name }
               ])
```

#### Do this instead:

results = JSON.parse(subject.body)
 +          expect(results).to include('results')
 +          expect(results['results'])
 +            .to include({ 'id' => @jd1.id,
 +                          'text' => @jd1.full_name },
 +                        { 'id' => @jd2.id,
 +                          'text' => @jd2.full_name },
 +                        { 'id' => @jd3.id,
 +                          'text' => @jd3.full_name },
 +                        'id' => @jd4.id,
 +                        'text' => @jd4.full_name)

### Order collections in your code if required for test purposes

Generally we don't want to write code that is tailored to ease of testing.  However, is certain circumstances this might be viable if the cost is not great and it makes for cleaner and straight-forward test statements.

For instance, this test code assumes a certain ordering for the method parameter `notify_list`:

```
expect(Pusher).to have_received(:trigger)
  .with('pusher_control',
        'job_posted',
        job_id:    job.id,
        job_title: job.title,
        company_name: company.name,
        notify_list: [job_developer.user.id, job_developer1.user.id])
```

In the code that actually calls the tested method, the collection is sorted:

```
jd_ids = job_developers.map { |jd| jd.user.id }.sort   # sort for test purposes
```

Note the comment in the code - this is important because a reader may not understand why the collection is being sorted.