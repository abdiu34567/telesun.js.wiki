### Temporary Cache Manager

The `TemporaryCacheManager` provides a simple way to store and retrieve short-lived data in your Telesun bot, perfect for handling temporary values or settings without requiring a database. Here’s a setup example and a summary of the main methods.

#### Example Setup with Telesun and `tCache` Access

```javascript
const telesun = new Telesun.config({
  telegram: "YOUR_TELEGRAM_TOKEN",
  tmemory: CacheService.getScriptCache(),
});

telesun.on("message", (ctx) => {
  ctx.tCache.setValue("status", "active");
});
```

### Key Methods in TemporaryCacheManager

1. **`getValue(key)`**

   - **Purpose**: Retrieve a value from the temporary cache.
   - **Example**:
     ```javascript
     const someValue = ctx.tCache.getValue("someKey");
     ```

2. **`setValue(key, value, time)`**

   - **Purpose**: Store a key-value pair in the cache, with an optional expiration time (default is 10 minutes).
   - **Example**:
     ```javascript
     ctx.tCache.setValue("status", "active", 300); // Store for 5 minutes
     ```

3. **`getValues(arrayOfKeys)`**

   - **Purpose**: Retrieve multiple values from the cache using an array of keys.
   - **Example**:
     ```javascript
     const values = ctx.tCache.getValues(["key1", "key2"]);
     ```

4. **`setValues(objectOfKeyValuePairs, time)`**

   - **Purpose**: Store multiple key-value pairs in the cache with an optional expiration time.
   - **Example**:
     ```javascript
     ctx.tCache.setValues({ page: 1, filter: "new" });
     ```

5. **`removeValue(key)`**

   - **Purpose**: Remove a specific key and its value from the cache.
   - **Example**:
     ```javascript
     ctx.tCache.removeValue("status");
     ```

6. **`removeValues(arrayOfKeys)`**
   - **Purpose**: Remove multiple keys and their values from the cache.
   - **Example**:
     ```javascript
     ctx.tCache.removeValues(["key1", "key2"]);
     ```
