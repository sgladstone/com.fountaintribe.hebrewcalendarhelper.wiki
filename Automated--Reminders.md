## Automated email reminders for yahrzeits and Hebrew birthdays

# Prerequisites

## Install the latest versions of the following extensions:

* https://civicrm.org/extensions/scheduled-communication

* https://civicrm.org/extensions/e-mail-api

## Verify CiviCRM CRON is set up properly

* Details at: https://wiki.civicrm.org/confluence/display/CRMDOC/Managing+Scheduled+Jobs

* Check your CRON status at: http://example.org/civicrm/a/#/status

## Verify Smart Group refresh
 Make sure the CRM scheduled job that forces the smart group cache to refresh is running frequently. (I suggest hourly).

To do this:

1. Click "Administer ... System Settings ... Scheduled Jobs"

2. Scroll down until you see the job named "Rebuild Smart Group Cache"

3. Verify that job matches this screen print:
![](http://extensionswiki.fountaintribe.com/hebrewcalendar/crm_scheduled_job_smartgroups.png)

If the smart group "Mourners observing a yahrzeit in exactly X days" is stale, then the reminders will not be what you expect. 
For more smart group details, see https://wiki.civicrm.org/confluence/display/CRMDOC/Smart+group+testing   

# Create your reminder rules #

1) Make sure you have 2 smart groups:

* Mourners observing a yahrzeit in exactly X days. (Use the custom yahrzeit search from this extension to create the smart group) 

* Individuals celebrating a Hebrew birthday in exactly Y days. (Use the Advanced search to search on the custom field "Next Hebrew Birthday", and create the smart group on those results.) 

2) Make sure you have 2 CiviCRM message templates

* Your yahrzeit message template should use the tokens from this extension for X days. (X needs to match the number you used in the previous step.)

* Your birthday message template should use the token "Next Hebrew Birthday"

3) Go into the CiviCRM back-office and click "Administer ... System Settings ... Scheduled Jobs"

4) Look for the one  "**Call Email2Each.Sendemails API (Daily)**
Sends an email to each contact "

5) Make sure that scheduled job is enabled and matches the screen print below: (use the smart group and template from steps 1 and 2 above)
![](http://extensionswiki.fountaintribe.com/hebrewcalendar/scheduled_job_parms.png)


6) Create additional scheduled jobs (as described in steps 4 and 5) for each type of reminder you want to send. 

# Automated reminders via snail mail

Some people prefer getting snail mail ( ie hard copy mail via the postal service). This could be because they do not have an email address, or simply they prefer hard copy.  Yet you still want to automate as much as this process as possible. ( you still have to pick up the reminders from your printer, and put them into envelopes.  This extension is not a miracle worker. 

You will still need to follow steps 1-2 above (ie make sure you have an appropriate smart group and message template)

3) Go into the CiviCRM back-office and click "Administer ... System Settings ... Scheduled Jobs"

4) Look for the one  "**Create 1 bundled PDF for entire group, email to staff/volunteer contact (Daily)**"

5) Make sure that scheduled job is enabled and matches the screen print below: (use the smart group and template from steps 1 and 2 above)
![](http://extensionswiki.fountaintribe.com/hebrewcalendar/scheduled_job_pdf_parms.png)


6) Create additional scheduled jobs (as described in steps 4 and 5) for each type of reminder you want to send. 








