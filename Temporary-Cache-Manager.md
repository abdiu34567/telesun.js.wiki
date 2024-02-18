The `TemporaryCacheManager` is designed to facilitate short-term data storage, making it easier to manage temporary state or information specific to user interactions. This can be particularly useful for scenarios like conversation states, caching results from API calls for a short duration, or temporarily storing user preferences during a bot session.

#### Usage Examples

Before diving into the methods, here's how you might initialize your bot and use the `TemporaryCacheManager`:

```javascript
const bot = new Telesun.connectBot("BOT_TOKEN")
                .temporaryMemory(CacheService);

bot.on("message", (ctx) => {
  const value = ctx.getTCacheValue("someKey"); // Attempt to retrieve a value
  if (value) {
    ctx.reply(`Cached value: ${value}`);
  } else {
    ctx.reply("No cached value found.");
  }
});
```

#### Methods Overview

Here's an overview of the methods provided by the `TemporaryCacheManager`:

- **`getTCacheValue(key)`**: Retrieves a value from the cache using a specific key.
- **`setTCacheValue(key, value, time)`**: Sets a value in the cache with a specified expiration time.
- **`getTCacheValues(arrayOfKeys)`**: Retrieves multiple values from the cache using an array of keys.
- **`setTCacheValues(objectOfKeyValuePairs, time)`**: Sets multiple values in the cache with the same expiration time using an object containing key-value pairs.
- **`removeTCacheValue(key)`**: Removes a specific key-value pair from the cache.
- **`removeTCacheValues(arrayOfKeys)`**: Removes multiple key-value pairs from the cache based on an array of keys.

##### Additional Usage Examples

**Setting a Cache Value:**

```javascript
bot.on("message", (ctx) => {
  ctx.setTCacheValue("userGreeting", "Hello there!", 300); // Cache value for 5 minutes
  ctx.reply("Your greeting is cached.");
});
```

**Retrieving Multiple Cache Values:**

```javascript
bot.on("command", (ctx) => {
  const keys = ["userGreeting", "lastCommand"];
  const values = ctx.getTCacheValues(keys);
  ctx.reply(`Cached Values: ${JSON.stringify(values)}`);
});
```

**Setting Multiple Cache Values:**

```javascript
bot.on("setup", (ctx) => {
  const keyValuePairs = {
    userGreeting: "Welcome!",
    lastInteraction: new Date().toISOString()
  };
  ctx.setTCacheValues(keyValuePairs, 600); // Cache values for 10 minutes
  ctx.reply("Your settings have been cached.");
});
```

**Removing a Cache Value:**

```javascript
bot.on("logout", (ctx) => {
  ctx.removeTCacheValue("userSession");
  ctx.reply("Your session has been cleared from the cache.");
});
```

#### Summary

The `TemporaryCacheManager` provides a convenient and efficient way to handle temporary data storage directly within your Telesun bot application, tailored for Google Apps Script environments. By leveraging these caching capabilities, developers can create more dynamic and responsive bot interactions without the need for complex database integrations or persistent storage solutions.