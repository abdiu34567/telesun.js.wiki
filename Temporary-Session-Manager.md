The `TemporarySessionManager` class is designed for Telegram bots running in the Google Apps Script environment, enabling the management of temporary sessions for users. This feature is particularly useful for creating a stateful interaction within a stateless HTTP context, allowing the bot to remember user data between messages or commands. Below is the detailed documentation, including usage examples.

#### Setup and Basic Usage

First, initialize your bot and connect it to a Google Spreadsheet for session management:

```javascript
const bot = new Telesun.connectBot("BOT_TOKEN")
             .temporaryMemory(CacheService);

bot.on("message", (ctx) => {
   ctx.getTSession();
});
```

This setup enables your bot to start handling messages with session management capabilities provided by `TemporarySessionManager`.

#### Methods Overview

- `getTSession()`: Initializes or retrieves the current user's temporary session.
- `getTSessionValue(key)`: Retrieves a value from the temporary session using a specified key.
- `setTSessionValue(key, value, time)`: Sets a value in the temporary session with an optional expiration time.
- `setTSessionValues(keyObj, time)`: Sets multiple values in the temporary session, with an optional expiration time for all values.
- `removeTSessionValue(key)`: Removes a value from the temporary session by its key.
- `deleteTSession()`: Completely deletes the current user's temporary session.
- `setStage(stage)`: Sets a stage in the temporary session, useful for controlling the flow of conversations.
- `clearStage()`: Clears the current stage from the temporary session.
- `getStage()`: Retrieves the current stage from the temporary session.

#### Usage Examples

**Initializing or Retrieving a Session**

```javascript
bot.on("message", (ctx) => {
   ctx.getTSession(); // Initializes or retrieves the current session
});
```

**Storing and Retrieving Session Values**

```javascript
bot.on("text", (ctx) => {
  // Setting a session value
  ctx.setTSessionValue("username", ctx.message.from.username, 3600); // Expires in 1 hour

  // Getting a session value
  const username = ctx.getTSessionValue("username");
  ctx.reply(`Hello, ${username}!`);
});
```

**Working with Stages**

```javascript
bot.on("command", (ctx) => {
  if (ctx.message.text === "/start") {
    ctx.setStage("welcome");
    ctx.reply("Welcome to the bot. What's your name?");
  } else if (ctx.getStage() === "welcome") {
    const name = ctx.message.text;
    ctx.setTSessionValue("name", name);
    ctx.clearStage(); // Move out of the welcome stage
    ctx.reply(`Nice to meet you, ${name}! How can I help you today?`);
  }
});
```

**Deleting Session Values or Entire Session**

```javascript
bot.on("command", (ctx) => {
  if (ctx.message.text === "/forgetme") {
    ctx.deleteTSession(); // Deletes the user's session
    ctx.reply("Your session has been cleared.");
  }
});

bot.on("text", (ctx) => {
  if (ctx.message.text.startsWith("remove ")) {
    const key = ctx.message.text.split(" ")[1];
    ctx.removeTSessionValue(key);
    ctx.reply(`${key} has been removed from your session.`);
  }
});
```

#### Note

Remember, this library is tailored for Google Apps Script runtime and does not support asynchronous methods due to the environment's limitations. This design ensures compatibility and smooth operation within Google's script-based ecosystem.

#### Summary

The `TemporarySessionManager` class provides a robust way to manage temporary sessions for users interacting with your Telegram bot. By leveraging Google Spreadsheet for session storage, it offers a straightforward approach to remember user data across messages or commands without relying on external databases. This functionality enriches user interaction, making it ideal for bots requiring stateful behavior in otherwise stateless HTTP contexts.