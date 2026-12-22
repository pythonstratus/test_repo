Hi Paul,

December 24 is now officially a holiday this year, and our ETL jobs don't account for it yet. You know this code better than anyone, so Ranjitha and I would really appreciate your help getting it in. I'm setting up 30 minutes at 11:00 AM today for the three of us. I know it's short notice, but we'd like to deploy today because Chinmay is out starting tomorrow.

WHAT WE NEED
1. Add December 24, 2026 (Christmas Eve) as a holiday in the ETL service. We believe the change goes in the hard-coded holiday logic in the date utils code (get holidays / holiday details).
2. Fix the holiday counts in the week data.
3. Deploy today. We don't have the current repository cloned, and a lot has changed since we last worked in it, so we'd like your help making and deploying the change safely.

EXPECTED DAILY JOB BEHAVIOR
When the previous day is a holiday, the job should skip normal processing, insert the holiday records into the log load table, and send the email:
- Friday 12/25 run: records 12/24 as a holiday
- Saturday 12/26 run: records 12/25 as a holiday

WEEK DATA ISSUE
Ranjitha changed the workdays for the month from 23 to 22 in entity dev, based on Diane's update, and reran the populate script. The holiday counts still didn't populate correctly:
- Week 4 (12/20 to 12/26): shows 0 holidays, should be 2 (12/24 and 12/25)
- Week 5 (12/27 to 1/2): shows 0 holidays, should be 1 (1/1)
The 2025 data looks correct, with 4 holidays showing for the holiday week last year.

QUESTIONS FOR THE CALL
1. Is the date utils change all we need for the daily jobs, or does something else need updating?
2. Which run is the first one affected: Wednesday night, Thursday, or Friday?
3. Does the week data script need a change too, or should the counts correct themselves once the holiday is added?
4. Your notes from last year's holiday change mention an end-of-month (EOM) item. What was it for, and do we need it this time?
5. What is the safest way to test and deploy this today, and who needs to be involved?

LATER, NOT TODAY
We'd like to talk about moving the holidays out of the code and into a table, so future changes are a simple data update.

If you have last year's change handy, please bring it to the call.

Thanks,
Santosh
