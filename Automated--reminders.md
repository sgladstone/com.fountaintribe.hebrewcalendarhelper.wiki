## Automated reminders for yahrzeits and Hebrew birthdays

**Prerequisites:**

Install the latest versions of the following extensions:

https://civicrm.org/extensions/civirules

https://civicrm.org/extensions/e-mail-api

https://civicrm.org/extensions/sms-api  (Only needed if you plan to send SMS/Text reminders)

**Smart Group caching:** Make sure the CRM scheduled job that forces the smart group cache to refresh is running frequently. (I suggest hourly). (https://wiki.civicrm.org/confluence/display/CRMDOC/Smart+group+testing)   If the smart group "yahrzeits observed in extactly X days" is stale, then the reminders will not be what you expect. 

**Follow these steps:**

1) Make sure you have 2 smart groups:

* Mourners observing a yahrzeit in exactly X days. (Use the custom yahrzeit search from this extension to create the smart group) 

* Individuals celebrating a Hebrew birthday in exactly Y days. (Use the Advanced search to search on the custom field "Next Hebrew Birthday", and create the smart group on those results.) 

2) Make sure you have 2 CiviCRM message templates

* Your yahrzeit message template should use the tokens from this extension for X days. (X needs to match the number you used in the previous step.)

* Your birthday message template should use the token "Next Hebrew Birthday"

3) Go into the CiviCRM back-office and click "Administer ... CiviRules"

4) Click the button "Add CiviRule"

5) Make sure your rule matches the screen print below: (use the smart group and template from steps 1 and 2 above)
![](http://fountaintribe.com/images/hebrewextension_wiki/civirule_yah.png)

6) Repeat steps 4 and 5 for each type of reminder you want to send. 




