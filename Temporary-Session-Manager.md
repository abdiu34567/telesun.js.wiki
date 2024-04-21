The `TemporarySessionManager` class is designed for Telegram bots running in the Google Apps Script environment, enabling the management of temporary sessions for users. This feature is particularly useful for creating a stateful interaction within a stateless HTTP context, allowing the bot to remember user data between messages or commands. Below is the detailed documentation, including usage examples.

#### Setup and Basic Usage

First, initialize your bot and connect it to a Google Spreadsheet for session management:

```javascript
const telesun = new Telesun.config({
      telegram: '7172550832:A*****1s1P-GsLAVw',
      tmemory: CacheService.getScriptCache()
    });

telesun.on("message", (ctx) => {
   //access temporary session
   ctx.tSession.setValue('id', '2232')
});
```

This setup enables your bot to start handling messages with session management capabilities provided by `TemporarySessionManager`.

#### Methods Overview

- `getSession()`: Initializes or retrieves the current user's temporary session.
- `getValue(key)`: Retrieves a value from the temporary session using a specified key.
- `setValue(key, value, time)`: Sets a value in the temporary session with an optional expiration time.
- `setValues(keyObj, time)`: Sets multiple values in the temporary session, with an optional expiration time for all values.
- `removeValue(key)`: Removes a value from the temporary session by its key.
- `delete()`: Completely deletes the current user's temporary session.
- `setStage(stage)`: Sets a stage in the temporary session, useful for controlling the flow of conversations.
- `clearStage()`: Clears the current stage from the temporary session.
- `getStage()`: Retrieves the current stage from the temporary session.

#### Usage Examples

```javascript
telesun.on("message", (ctx) => {
   ctx.tSession.getSession(); // Initializes or retrieves the current session
});
```

**Storing and Retrieving Session Values**

```javascript
telesun.on("text", (ctx) => {

  // Setting a session value
  ctx.tSession.setValue("username", ctx.from().username, 3600); // Expires in 1 hour

  // Getting a session value
  const username = ctx.tsession.getValue("username");
  ctx.reply(`Hello, ${username}!`);
});
```

**Working with Stages**

```javascript
telesun.on("command", (ctx) => {

  if (ctx.message.text === "/start") {
    ctx.tSession.setStage("welcome");
    ctx.reply("Welcome to the bot. What's your name?");
  } else if (ctx.getStage() === "welcome") {
    const name = ctx.message().text;
    ctx.tSession.setValue("name", name);
    ctx.tSession.clearStage(); // Move out of the welcome stage
    ctx.reply(`Nice to meet you, ${name}! How can I help you today?`);
  }
});
```

**Deleting Session Values or Entire Session**

```javascript
telesun.on("command", (ctx) => {

  if (ctx.message.text === "/forgetme") {
    ctx.tSession.delete(); // Deletes the user's session
    ctx.reply("Your session has been cleared.");
  }
});

telesun.on("text", (ctx) => {

  if (ctx.message.text.startsWith("remove ")) {
    const key = ctx.message().text.split(" ")[1];
    ctx.tSession.removeValue(key);
    ctx.reply(`${key} has been removed from your session.`);
  }
});
```