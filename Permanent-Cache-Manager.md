The `Permanent Cache Manager` facilitates seamless interaction with Google Apps Script's Cache Service, providing methods to get, set, and remove values in a persistent manner.

#### Example Usage

Here's how you might initialize your bot and use the `PermanentCacheManager` within an event listener:

```javascript
const bot = new Telesun.connectBot("YOUR_BOT_TOKEN")
               .permanentMemory(PropertiesService);

bot.on("message", (ctx) => {
   const welcomeMessage = ctx.getPCacheValue('welcomeMessage') || 'Welcome to our bot!';
   ctx.reply(welcomeMessage);
});
```

#### Methods Overview

The `PermanentCacheManager` includes several methods for interacting with the cache:

- `getPCacheValue(key)`: Retrieves a value from the cache using its key.
- `getPCache()`: Retrieves all key-value pairs stored in the permanent cache.
- `setPCacheValue(key, value)`: Stores a value in the cache under the specified key.
- `setPCacheValues(objectOfKeyValuePairs)`: Stores multiple key-value pairs in the cache at once.
- `removePCacheValue(key)`: Removes a specific key-value pair from the cache.
- `deletePCache()`: Clears all data stored in the permanent cache.

#### Detailed Method Usage

##### `getPCacheValue`

**Parameters:**
- `key`: The key for the cache value to retrieve.

**Example:**

```javascript
let userSettings = ctx.getPCacheValue('userSettings');
if (!userSettings) {
  // Default settings or prompt user for settings
}
```

##### `setPCacheValue`

**Parameters:**
- `key`: The key under which to store the value.
- `value`: The value to store in the cache.

**Example:**

```javascript
ctx.setPCacheValue('userSettings', JSON.stringify({ theme: 'dark', notifications: true }));
```

##### `setPCacheValues`

**Parameters:**
- `objectOfKeyValuePairs`: An object containing keys and values to store in the cache.

**Example:**

```javascript
ctx.setPCacheValues({
  userSettings: JSON.stringify({ theme: 'dark', notifications: true }),
  lastVisited: new Date().toISOString()
});
```

##### `removePCacheValue`

**Parameters:**
- `key`: The key of the cache value to remove.

**Example:**

```javascript
ctx.removePCacheValue('lastVisited');
```

#### Summary

The `PermanentCacheManager` is an essential tool for developers working with Telegram bots on the Google Apps Script platform, providing a robust and flexible way to manage persistent data storage. Its suite of methods enables bots to remember information about users, sessions, or any other data that needs to be retained over time, thus enhancing the overall user experience and functionality of the bot.