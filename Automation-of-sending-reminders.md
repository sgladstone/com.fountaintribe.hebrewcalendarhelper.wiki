# Automate mourners receiving a email reminder about upcoming yahrzeits

**Follow these steps:**

1) Make sure you have a smart group of mourners observing a yahrzeit in exactly X days. (Use the custom yahrzeit search from this extension to create the smart group)

2) Make sure you have a CiviCRM message template you like that uses the tokens from this extension for X days. (X needs to match the number you used in the previous step.)

3) Install the latest versions of the following extensions:

https://civicrm.org/extensions/civirules

https://civicrm.org/extensions/e-mail-api

https://civicrm.org/extensions/sms-api  (Only needed if you plan to send SMS/Text reminders)

4) Go into the CiviCRM back-office and click "Administer ... CiviRules"

5) Click the button "Add CiviRule"

6) Make sure your rule matches the screen print below:
![](http://fountaintribe.com/images/hebrewextension_wiki/civirule_yah.png)

