The `TemporarySessionManager` class is designed for Telegram bots running in the Google Apps Script environment, enabling the management of temporary sessions for users. This feature is particularly useful for creating a stateful interaction within a stateless HTTP context, allowing the bot to remember user data between messages or commands. Below is the detailed documentation, including usage examples.

#### Setup and Basic Usage

First, initialize your bot and connect it to a Google Spreadsheet for session management:

```javascript
const bot = new Telesun.connectBot("BOT_TOKEN")

bot.on("message", (ctx) => {
   //config 
   ctx.tmemory(CacheService);

   //access temporary cache
   ctx.tcache.setValue('name', 'abdi');

   //access temporary session
   ctx.tsession.setValue('id', '2232')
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

**Initializing or Retrieving a Session**

```javascript
bot.on("message", (ctx) => {
   //config 
   ctx.tmemory(CacheService);
   ctx.tsession.getSession(); // Initializes or retrieves the current session
});
```

**Storing and Retrieving Session Values**

```javascript
bot.on("text", (ctx) => {
  //config 
   ctx.tmemory(CacheService);

  // Setting a session value
  ctx.tsession.setValue("username", ctx.from().username, 3600); // Expires in 1 hour

  // Getting a session value
  const username = ctx.tsession.getValue("username");
  ctx.reply(`Hello, ${username}!`);
});
```

**Working with Stages**

```javascript
bot.on("command", (ctx) => {
   //config 
   ctx.tmemory(CacheService);

  if (ctx.message.text === "/start") {
    ctx.tsession.setStage("welcome");
    ctx.reply("Welcome to the bot. What's your name?");
  } else if (ctx.getStage() === "welcome") {
    const name = ctx.message().text;
    ctx.tsession.setValue("name", name);
    ctx.tsession.clearStage(); // Move out of the welcome stage
    ctx.reply(`Nice to meet you, ${name}! How can I help you today?`);
  }
});
```

**Deleting Session Values or Entire Session**

```javascript
bot.on("command", (ctx) => {
  //config 
   ctx.tmemory(CacheService);

  if (ctx.message.text === "/forgetme") {
    ctx.tsession.delete(); // Deletes the user's session
    ctx.reply("Your session has been cleared.");
  }
});

bot.on("text", (ctx) => {
   //config 
   ctx.tmemory(CacheService);

  if (ctx.message.text.startsWith("remove ")) {
    const key = ctx.message().text.split(" ")[1];
    ctx.tsession.removeValue(key);
    ctx.reply(`${key} has been removed from your session.`);
  }
});
```

#### Note

Remember, this library is tailored for Google Apps Script runtime and does not support asynchronous methods due to the environment's limitations. This design ensures compatibility and smooth operation within Google's script-based ecosystem.

#### Summary

The `TemporarySessionManager` class provides a robust way to manage temporary sessions for users interacting with your Telegram bot. By leveraging Google Spreadsheet for session storage, it offers a straightforward approach to remember user data across messages or commands without relying on external databases. This functionality enriches user interaction, making it ideal for bots requiring stateful behavior in otherwise stateless HTTP contexts.