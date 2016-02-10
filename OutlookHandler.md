###Intro

The OutlookHandler can interact with Microsoft Outlook to easily send emails in one line.
The OutlookHandler class can specify numerous recipients and attachments as well as setting the importance of the mail.

There are not many other changes to be made, some notable ones I'm thinking of implementing are:
- Set Carbon Copy (CC) recipient(s)
- Set Blind Carbon Copy (BCC) recipient(s)
- Possibly additions to read mail as well

### Sending Mail
    string subject = "Subject";
    string body = "Body of mail";
    string recipient = "JohnSmith@example.com";
    List<string> recipeints = new List<string>(){ "JohnSmith@example.com", "MarySmith@example.com" };
    string attachmentPath = "C:\\ImportantFile.docx";
    List<string> attachmentPaths = new List<string(){ "C:\\ImportantFileOne.docx", "C:\\ImportantFileTwo.docx" };

    OutlookHandler outlookHandler = new OutlookHandler();
    outlookHandler.sendMail(subject, body, recipient);
    outlookHandler.sendMail(subject, body, recipients);
    outlookHandler.sendMail(subject, body, recipient, attachmentPath);
    outlookHandler.sendMail(subject, body, recipients, attachmentPath);
    outlookHandler.sendMail(subject, body, recipient, attachmentPaths);
    outlookHandler.sendMail(subject, body, recipients, attachmentPaths);

    // Also each of these methods can also use the optional named parameter "importance"
    // 0=low, 1=normal, 2=high - default is normal
    outlookHandler.sendMail(subject, body, recipients, attachmentPaths, importance: 2);

Basically - you can call sendMail() with your subject and body strings then any combination of strings or List\<string>s for the recipeint(s) and attachment path(s).