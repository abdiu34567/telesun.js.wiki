### Permanent Cache Manager Overview

The `PermanentCacheManager` in Telesun is used for storing and retrieving data with Google Apps Script’s `PropertiesService`. Here’s a quick guide to the main methods available:

#### Example of Setting Up Telesun with `pCache` Access

```javascript
const telesun = new Telesun.config({
  telegram: "YOUR_TELEGRAM_TOKEN",
  pmemory: PropertiesService.getScriptProperties(),
});

telesun.on("message", (ctx) => {
  const welcomeMessage = ctx.pCache.getValue("welcomeMessage");
  ctx.reply(welcomeMessage);
});
```

### Key Methods in PermanentCacheManager

1. **`getValue(key)`**

   - **Purpose**: Retrieve a value based on a key from memory.
   - **Example**:
     ```javascript
     const value = ctx.pCache.getValue("someKey");
     ```

2. **`getCache()`**

   - **Purpose**: Retrieve all stored properties.
   - **Example**:
     ```javascript
     const allData = ctx.pCache.getCache();
     ```

3. **`setValue(key, value)`**

   - **Purpose**: Store a single key-value pair.
   - **Example**:
     ```javascript
     ctx.pCache.setValue("newKey", "newValue");
     ```

4. **`setValues(objectOfKeyValuePairs)`**

   - **Purpose**: Store multiple key-value pairs.
   - **Example**:
     ```javascript
     ctx.pCache.setValues({ key1: "value1", key2: "value2" });
     ```

5. **`removeValue(key)`**

   - **Purpose**: Remove a specific key from memory.
   - **Example**:
     ```javascript
     ctx.pCache.removeValue("keyToRemove");
     ```

6. **`delete()`**
   - **Purpose**: Clear all stored data.
   - **Example**:
     ```javascript
     ctx.pCache.delete();
     ```
