#MSController Wiki
----------------------------
## ExcelHandler
The ExcelHandler class allows you to open an excel spreadsheet and read and write to a specified cell or to the last cell in a specified row or column.
  
####Read specified cell
    ExcelHandler excelHandler = new ExcelHandler();
    string data = excelHandler.getCell("A", 1);
    excelHandler.close();

####Read last cell in row/column


----------------------------
## OutlookHandler
TODO