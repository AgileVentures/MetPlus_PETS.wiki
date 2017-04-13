This is an overview of "lessons learned" when we converted our dev and test DB from sqlite3 to postgresql (April, 2017).  These provide lessons in how to avoid certain problems when testing against postgresql.  These problems arose, generally, from the 1) sqlite3 does not impose some DB constraints, and 

1. Do not assume any specific ordering when fetching unordered collections.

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

 