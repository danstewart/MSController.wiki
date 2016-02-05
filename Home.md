#MSController Wiki
----------------------------
## ExcelHandler
The ExcelHandler class allows you to open an excel spreadsheet and read and write to a specified cell or to the last cell in a specified row or column.
  
####Read specified cell
    ExcelHandler excelHandler = new ExcelHandler();
    excelHandler.open(path);
    string data = excelHandler.getCell("A", 1);  // Gets value from cell A1
    excelHandler.close();

####Read last cell in row/column
    ExcelHandler excelHandler = new ExcelHandler();
    excelHandler.open(path);
    string dataOne = excelHandler.getLastCellInColumn("A");  // Gets value from last occupied cell in column A
    string dataTwo = excelHandler.getLastCellInRow(1);  // Gets value from last occupied cell in row 1
    excelHandler.close();


----------------------------
## OutlookHandler
The OutlookHandler can send an email easily with one or more recipients and zero, one or more attachments.
  
####Send mail
    OutlookHandler outlookHandler = new OutlookHandler();
    // recipeint and attachmentPath can either be strings or List<string>s - attachmentPath is optional
    outlookHandler.sendMail(subject, body, recipient, attachmentPath);  