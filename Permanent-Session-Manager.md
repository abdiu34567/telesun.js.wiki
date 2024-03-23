The `PermanentSessionManager` is designed to handle session data for users interacting with a Telegram bot. This data is stored persistently, so it can be accessed across different sessions and bot restarts, enabling a personalized user experience.

#### Example Usage

First, connect your bot using the bot token:

```javascript
const bot = new Telesun.connectBot("BOT_TOKEN")
```

Then, interact with the session in your message handler:

```javascript
bot.on("message", (ctx) => {
    //config 
    ctx.pmemory(PropertiesService)

    //usage permanent session
    ctx.psession.setValue('id', '2232')
});
```

#### Methods Overview

- `getSession()`: Retrieves the current session object for the user.
- `getValue(key)`: Retrieves a specific value from the session using its key.
- `setValue(key, value)`: Sets a specific value in the session.
- `setValues(keyObj)`: Sets multiple session values based on the provided object.
- `removeValue(key)`: Removes a specific value from the session.
- `delete()`: Deletes the entire session for the user.

##### `getSession`

**Usage:**

Retrieve the current session object, which contains all session data for the user.

```javascript
bot.on("message", (ctx) => {
   //config 
   ctx.pmemory(PropertiesService)

   const session = ctx.psession.getSession();
   // Use the session data here
});
```

##### `getValue(key)`

**Usage:**

Retrieve a specific value from the user's session.

```javascript
bot.on("message", (ctx) => {
   //config 
   ctx.pmemory(PropertiesService)
 
   const favoriteColor = ctx.psession.getValue("favoriteColor");
   ctx.reply(`Your favorite color is ${favoriteColor}`);
});
```

##### `setValue(key, value)`

**Usage:**

Set a specific session value.

```javascript
bot.on("message", (ctx) => {
   //config 
   ctx.pmemory(PropertiesService)

   ctx.psession.setValue("favoriteColor", "blue");
   ctx.reply("Your favorite color has been set to blue.");
});
```

##### `setValues(keyObj)`

**Usage:**

Set multiple session values at once.

```javascript
bot.on("message", (ctx) => {
   //config 
   ctx.pmemory(PropertiesService)

   ctx.psession.setValues({ favoriteColor: "blue", age: 30 });
   ctx.reply("Your favorite color and age have been updated.");
});
```

##### `removeValue(key)`

**Usage:**

Remove a specific value from the session.

```javascript
bot.on("message", (ctx) => {
   //config 
   ctx.pmemory(PropertiesService)

   ctx.psession.removeValue("favoriteColor");
   ctx.reply("Your favorite color has been removed from your session.");
});
```

##### `delete`

**Usage:**

Delete the entire session for the user.

```javascript
bot.on("message", (ctx) => {
   //config 
   ctx.pmemory(PropertiesService)

   ctx.psession.delete();
   ctx.reply("Your session has been deleted.");
});
```

#### Summary

The `PermanentSessionManager` provides essential functionality for managing session data in a Telegram bot, especially useful for creating personalized and stateful interactions within bots. By leveraging this class, developers can easily store, access, and manage user-specific data across bot sessions, enhancing the user experience.