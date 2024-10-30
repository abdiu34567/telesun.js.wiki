The `SheetManager` class makes it easy for your Telegram bot to interact with Google Sheets, performing operations like reading, writing, and organizing data within a Google Sheet. This class works in the Google Apps Script environment, so your bot can directly use Google Sheets without extra configuration.

**Note**: You don't need to provide a `spreadSheetId` if the sheet is embedded within the same Google Apps Script project as your bot.

### Quick Start

To get started, connect your bot to Telesun and specify the Google Sheet ID (if it's external):

```javascript
const telesun = new Telesun({
  telegram: "YOUR_BOT_TOKEN",
  spreadSheetId: "YOUR_SHEET_ID",
});

telesun.on("message", (ctx) => {
  ctx.sheet("Sheet1").appendRow(["Data1", "Data2", "Data3"]);
});
```

Replace `YOUR_BOT_TOKEN` and `YOUR_SHEET_ID` with your actual bot token and sheet ID. Also, make sure to replace `"Sheet1"` with the name of your Google Sheet.

### Main Operations

Here’s a breakdown of key operations you can perform on your sheet:

#### Adding and Managing Data

- **`appendRow(dataArray)`**: Adds a new row at the bottom of the sheet.
- **`clear()`**: Clears all data from the sheet.
- **`clearByRange(row, col, numCol, numRow)`**: Clears data in a specific range.
- **`clearValue(row, col)`**: Clears a single cell.

#### Searching Data

- **`findOne(query)`**: Finds the first cell that matches the query.
- **`findAll(query)`**: Finds all cells that match the query.

#### Deleting Rows and Columns

- **`deleteRow(rowNum)`** / **`deleteRows(rowIndex, howMany)`**: Deletes rows.
- **`deleteColumn(colNum)`** / **`deleteColumns(colIndex, howMany)`**: Deletes columns.

#### Getting Data

- **`getSheetData()`**: Returns all data as a 2D array.
- **`getLastColumn()`**: Gets the last column with data.
- **`getLastRow()`**: Gets the last row with data.

#### Inserting Rows and Columns

- **`insertRowAfter(rowNum)`** / **`insertRowBefore(rowNum)`**: Adds rows at specific positions.
- **`insertColumnAfter(colNum)`** / **`insertColumnBefore(colNum)`**: Adds columns at specific positions.

#### Moving Content

- **`moveColumns(range, destinationIndex)`**: Moves a column range.
- **`moveRows(range, destinationIndex)`**: Moves a row range.

#### Sorting and Naming

- **`sortByColumn(columnPosition, ascending)`**: Sorts the sheet by a column.
- **`setName(name)`**: Renames the sheet.

### Example: User Registration

To capture user input in a Google Sheet, you could use the following code:

```javascript
telesun.on("message", (ctx) => {
  const userMessage = ctx.update.message.text;
  ctx.sheet("UserResponses").appendRow([userMessage]);
});
```

### Advanced Operations

For more specific tasks, like sorting or finding data, here’s what you can do:

**Sorting Data:**

```javascript
ctx.sheet("Sheet1").sortByColumn(1, true); // Sorts by the first column in ascending order.
```

**Finding Data:**

```javascript
const results = ctx.sheet("Sheet1").findAll("search term");
results.forEach((cell) => {
  // Process each matched cell here
});
```

### In Summary

The `SheetManager` class simplifies Google Sheet integration in your Telegram bot. By using this, your bot can effortlessly handle data from Sheets, allowing you to focus on creating interactive experiences for your users.
