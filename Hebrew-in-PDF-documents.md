
## Part 1) Install the Hebrew alphabet for the server operating system 
  
  On CentOS, I use the following command:
  `==>   yum install "@Hebrew Support"`
  
## Part 2) Install "wkhtmltopdf" version 0.12.3 or better

  You can download a pre-compiled distribution: 
  http://wkhtmltopdf.org/downloads.html
  
  Or build it from source: 
  https://github.com/wkhtmltopdf/wkhtmltopdf

## Part 3) Tell CiviCRM to use wkhtmltopdf

In the CiviCRM back office area, click "Administer ....  System Settings .... Misc."  then fill in the absolute path to where wkhtmltopdf is located on the server.

(Direct URL is http://something.org/civicrm/admin/setting/misc?reset=1 )


***

This is necessary with most languages because the DOMPDF (the PDF engine that is part of CiviCRM core) can only handle the English alphabet.