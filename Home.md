#MSController Wiki
----------------------------
The MSController is a small C# library that reduces boilerplate code needed to interact with the Microsoft.Interop libraries.   

Currently supports Microsoft Excel and Outlook - not sure what other applications if any could be supported in the future.  
See below for some short example code snippets or look at the other pages for more in depth examples.

###ExcelHandler
    ExcelHandler excelHandler = new ExcelHandler();
    excelHandler.open("C:\\MySpreadsheet.xlsx");
    string data = excelHandler.getCell("A", 1);
    excelHandler.writeCell("A", 2, "Some Data");
    excelHandler.close(true);  // Specifying true will save the spreadsheet


###OutlookHandler
    OutlookHandler outlookHandler = new OutlookHandler();
    outlookHandler.sendMail("Subject", "Body", "JohnSmith@example.com", "C:\\Path\\To\\Attachment.docx");