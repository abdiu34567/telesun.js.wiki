The `PermanentSessionManager` is designed to handle session data for users interacting with a Telegram bot. This data is stored persistently, so it can be accessed across different sessions and bot restarts, enabling a personalized user experience.

#### Example Usage

First, connect your bot using the bot token:

```javascript
const bot = new Telesun.connectBot("BOT_TOKEN")
            .permanentMemory(PropertiesService);
```

Then, interact with the session in your message handler:

```javascript
bot.on("message", (ctx) => {
   ctx.getPSession();
});
```

#### Methods Overview

- `getPSession()`: Retrieves the current session object for the user.
- `getPSessionValue(key)`: Retrieves a specific value from the session using its key.
- `setPSessionValue(key, value)`: Sets a specific value in the session.
- `setPSessionValues(keyObj)`: Sets multiple session values based on the provided object.
- `removePSessionValue(key)`: Removes a specific value from the session.
- `deletePSession()`: Deletes the entire session for the user.

##### `getPSession`

**Usage:**

Retrieve the current session object, which contains all session data for the user.

```javascript
bot.on("message", (ctx) => {
   const session = ctx.getPSession();
   // Use the session data here
});
```

##### `getPSessionValue(key)`

**Usage:**

Retrieve a specific value from the user's session.

```javascript
bot.on("message", (ctx) => {
   const favoriteColor = ctx.getPSessionValue("favoriteColor");
   ctx.reply(`Your favorite color is ${favoriteColor}`);
});
```

##### `setPSessionValue(key, value)`

**Usage:**

Set a specific session value.

```javascript
bot.on("message", (ctx) => {
   ctx.setPSessionValue("favoriteColor", "blue");
   ctx.reply("Your favorite color has been set to blue.");
});
```

##### `setPSessionValues(keyObj)`

**Usage:**

Set multiple session values at once.

```javascript
bot.on("message", (ctx) => {
   ctx.setPSessionValues({ favoriteColor: "blue", age: 30 });
   ctx.reply("Your favorite color and age have been updated.");
});
```

##### `removePSessionValue(key)`

**Usage:**

Remove a specific value from the session.

```javascript
bot.on("message", (ctx) => {
   ctx.removePSessionValue("favoriteColor");
   ctx.reply("Your favorite color has been removed from your session.");
});
```

##### `deletePSession`

**Usage:**

Delete the entire session for the user.

```javascript
bot.on("message", (ctx) => {
   ctx.deletePSession();
   ctx.reply("Your session has been deleted.");
});
```

#### Summary

The `PermanentSessionManager` provides essential functionality for managing session data in a Telegram bot, especially useful for creating personalized and stateful interactions within bots. By leveraging this class, developers can easily store, access, and manage user-specific data across bot sessions, enhancing the user experience. Remember, this library is designed for synchronous execution in Google Apps Script runtime, ensuring compatibility and ease of use within that environment.