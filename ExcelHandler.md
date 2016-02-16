### Intro
The ExcelHandler can interact with Microsoft Excel in a number of ways such as creating spreadsheets, reading and writing data and creating, deleting and renaming worksheets - and others to be added in the future.

To use the ExcelHandler you must first create a new ExcelHandler object, open a spreadsheet, do your stuff and then finally close it.
    ```C#
    // The path to the spreadsheet
    string path = "C:\\Spreadsheet.xlsx";  

    // The worksheet to open [Optional]
    string sheet = "Finances";  

    // Whether to save the spreadsheet or not when closing [Optional, default=false]
    bool save = true;  

    ExcelHandler excelHandler = new ExcelHandler();
    excelHandler.open(path, sheet);
    // Do your stuff
    excelHandler.close(save);
```



### Reading from a spreadsheet
    string column = "A";
    int row = 1;

    // Get value from a cell
    string data = excelHandler.getCell(column, row);

    // Get value from last cell in a column
    string data = excelHandler.getLastCellInColumn(column);

    // Get value from last cell in a row
    string data = excelHandler.getLastCellInRow(row);

    // Get every value from a column
    List<string> data = excelHandler.getAllInColumn(column);

    // Get every value from a row
    List<string> data = excelHandler.getAllInRow(row);


###TODO - Still not complete