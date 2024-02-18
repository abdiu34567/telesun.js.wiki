The `SheetManager` class is designed to facilitate interaction with Google Sheets, allowing a Telegram bot to perform various operations such as reading, writing, and manipulating data within a specified Google Sheet. This class leverages the Google Apps Script environment, ensuring seamless integration with Google's suite of services.

#### Usage Examples

Before utilizing the `SheetManager`, establish a connection with your Telegram bot and specify the Google Sheet ID as shown:

```javascript
const bot = new Telesun.connectBot("YOUR_BOT_TOKEN");
telesun.connectToSpreadSheet("YOUR_SHEET_ID");

bot.on("message", (ctx) => {
   ctx.sheet("Sheet1").appendRow(["Data1", "Data2", "Data3"]);
});
```

**Important**: Replace `"YOUR_BOT_TOKEN"` and `"YOUR_SHEET_ID"` with your actual bot token and Google Sheet ID, respectively. Ensure that `"Sheet1"` is replaced with the actual name of your sheet, which cannot be `"____SHEET____"` as it's a placeholder for demonstration purposes.

#### Sheet Operations

The `SheetManager` provides a comprehensive set of methods to interact with your sheets:

- `appendRow(arrayOfValues)`: Adds a new row with the specified values at the bottom of the sheet.
- `clear()`: Clears all data from the sheet.
- `clearByRange(row, col, numCol, numRow)`: Clears a specific range within the sheet.
- `clearValue(row, col)`: Clears the value of a specific cell.
- `findOne(query)`: Finds the next cell matching the query.
- `findAll(query)`: Finds all cells matching the query.
- `deleteColumn(colNum)`, `deleteColumns(colIndex, howMany)`: Deletes specific column(s).
- `deleteRow(rowNum)`, `deleteRows(rowIndex, howMany)`: Deletes specific row(s).
- `getSheetData()`: Retrieves all data from the sheet.
- `getLastColumn()`, `getLastRow()`: Gets the last column or row with data.
- `insertColumnAfter(indexCol)`, `insertColumnBefore(indexCol)`, `insertColumns(indexCol, howMany)`: Inserts new column(s).
- `insertRowAfter(afterPosition)`, `insertRowBefore(beforePosition)`, `insertRows(rowIndex, numRows)`: Inserts new row(s).
- `moveColumns(range, destinationIndex)`, `moveRows(range, destinationIndex)`: Moves columns or rows to a new position.
- `setName(name)`: Sets a new name for the sheet.
- `sortByColumn(columnPosition, ascending = true)`: Sorts the sheet by a specific column.
- `saveOne(value, row, col)`, `saveMany(arrayOfRows, row, col)`: Saves a single value or multiple values to specific cells.
- `getValue(row, col)`, `getValues(row, col, numRow, numCol)`: Retrieves the value(s) of specific cell(s).

#### Advanced Usage

Performing complex operations such as sorting, finding, or manipulating data can significantly enhance your bot's interaction with Google Sheets. For example, sorting data by a specific column:

```javascript
ctx.sheet("Sheet1").sortByColumn(1, true);
```

Or finding and processing data within the sheet:

```javascript
let foundCells = ctx.sheet("Sheet1").findAll("SearchQuery");
foundCells.forEach(cell => {
   // Process each found cell
});
```

#### Conclusion

The `SheetManager` class offers a robust and intuitive way to manage Google Sheets within a Telegram bot environment, especially tailored for Google Apps Script. Through its comprehensive set of operations, bots can seamlessly read, write, and manipulate sheet data, enhancing the bot's capabilities and interaction with users.