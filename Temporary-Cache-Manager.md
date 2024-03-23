The `TemporaryCacheManager` is designed to facilitate short-term data storage, making it easier to manage temporary state or information specific to user interactions. This can be particularly useful for scenarios like conversation states, caching results from API calls for a short duration, or temporarily storing user preferences during a bot session.

#### Usage Examples

Before diving into the methods, here's how you might initialize your bot and use the `TemporaryCacheManager`:

```javascript
const bot = new Telesun.connectBot("BOT_TOKEN")
                

bot.on("message", (ctx) => {
  //config
  ctx.tmemory(CacheService);

  const value = ctx.getValue("someKey"); // Attempt to retrieve a value
  if (value) {
    ctx.reply(`Cached value: ${value}`);
  } else {
    ctx.reply("No cached value found.");
  }
});
```

#### Methods Overview

Here's an overview of the methods provided by the `TemporaryCacheManager`:

- **`getValue(key)`**: Retrieves a value from the cache using a specific key.
- **`setValue(key, value, time)`**: Sets a value in the cache with a specified expiration time.
- **`getValues(arrayOfKeys)`**: Retrieves multiple values from the cache using an array of keys.
- **`setValues(objectOfKeyValuePairs, time)`**: Sets multiple values in the cache with the same expiration time using an object containing key-value pairs.
- **`removeValue(key)`**: Removes a specific key-value pair from the cache.
- **`removeValues(arrayOfKeys)`**: Removes multiple key-value pairs from the cache based on an array of keys.

##### Additional Usage Examples

**Setting a Cache Value:**

```javascript
bot.on("message", (ctx) => {
  //config
  ctx.tmemory(CacheService);

  ctx.tcache.setValue("userGreeting", "Hello there!", 300); // Cache value for 5 minutes
  ctx.reply("Your greeting is cached.");
});
```

**Retrieving Multiple Cache Values:**

```javascript
bot.on("command", (ctx) => {
  //config
  ctx.tmemory(CacheService);

  const keys = ["userGreeting", "lastCommand"];
  const values = ctx.tcache.getValues(keys);
  ctx.reply(`Cached Values: ${JSON.stringify(values)}`);
});
```

**Setting Multiple Cache Values:**

```javascript
bot.on("setup", (ctx) => {
   //config
  ctx.tmemory(CacheService);
  const keyValuePairs = {
    userGreeting: "Welcome!",
    lastInteraction: new Date().toISOString()
  };
  ctx.tcache.setValues(keyValuePairs, 600); // Cache values for 10 minutes
  ctx.reply("Your settings have been cached.");
});
```

**Removing a Cache Value:**

```javascript
bot.on("logout", (ctx) => {
    //config
  ctx.tmemory(CacheService);
  ctx.tcache.removeValue("userSession");
  ctx.reply("Your session has been cleared from the cache.");
});
```

#### Summary

The `TemporaryCacheManager` provides a convenient and efficient way to handle temporary data storage directly within your Telesun bot application, tailored for Google Apps Script environments. By leveraging these caching capabilities, developers can create more dynamic and responsive bot interactions without the need for complex database integrations or persistent storage solutions.