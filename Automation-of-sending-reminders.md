## Automate sending email reminders about upcoming yahrzeits and Hebrew birthdays

**Follow these steps:**

1) Make sure you have a smart group for:
     a) Mourners observing a yahrzeit in exactly X days. (Use the custom yahrzeit search from this extension to create the smart group)
     b) Individuals celebrating a Hebrew birthday in exactly Y days. (Use the Advanced search to search on the custom field "Next Hebrew Birthday", and create the smart group on those results.) 

2) Make sure you have a CiviCRM message templates
     a) Your yahrzeit message template should use the tokens from this extension for X days. (X needs to match the number you used in the previous step.)

     b) Your birthday message template should use the token "Next Hebrew Birthday"

3) Install the latest versions of the following extensions:

https://civicrm.org/extensions/civirules

https://civicrm.org/extensions/e-mail-api

https://civicrm.org/extensions/sms-api  (Only needed if you plan to send SMS/Text reminders)

4) Go into the CiviCRM back-office and click "Administer ... CiviRules"

5) Click the button "Add CiviRule"

6) Make sure your rule matches the screen print below: (use the smart group and template from steps 1 and 2 above)
![](http://fountaintribe.com/images/hebrewextension_wiki/civirule_yah.png)

7) Repeat steps 5 & 6 for each type of reminder you want to send. 




