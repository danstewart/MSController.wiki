#MSController Wiki
----------------------------
## ExcelHandler
Moved to page 2.

----------------------------
## OutlookHandler
The OutlookHandler can send an email easily with one or more recipients and zero, one or more attachments.
  
####Send mail
    OutlookHandler outlookHandler = new OutlookHandler();
    // recipeint and attachmentPath can either be strings or List<string>s - attachmentPath is optional
    outlookHandler.sendMail(subject, body, recipient, attachmentPath);  