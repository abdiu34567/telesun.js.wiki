### Temporary Session Manager

The `TemporarySessionManager` is used to handle short-lived session data stored in cache memory, ideal for temporary information that doesn’t need to be saved permanently. Below is a setup example and a summary of the main methods.

#### Example of Setting Up Telesun with `tSession` Access

```javascript
const telesun = new Telesun.config({
  telegram: "YOUR_TELEGRAM_TOKEN",
  tmemory: CacheService.getScriptCache(),
});

telesun.on("message", (ctx) => {
  // Store data temporarily in the session
  ctx.tSession.setValue("id", "2232");
});
```

### Key Methods in TemporarySessionManager

1. **`getSession()`**

   - **Purpose**: Retrieve the temporary session data for the current user.
   - **Example**:
     ```javascript
     const sessionData = ctx.tSession.getSession();
     ```

2. **`getValue(key)`**

   - **Purpose**: Retrieve a specific value from the temporary session.
   - **Example**:
     ```javascript
     const userId = ctx.tSession.getValue("id");
     ```

3. **`setValue(key, value, time)`**

   - **Purpose**: Store a key-value pair in the session temporarily, with an optional expiry time (default is 10 minutes).
   - **Example**:
     ```javascript
     ctx.tSession.setValue("status", "active", 300); // Store for 5 minutes
     ```

4. **`setValues(objectOfKeyValuePairs, time)`**

   - **Purpose**: Store multiple key-value pairs in the session temporarily, with an optional expiry time.
   - **Example**:
     ```javascript
     ctx.tSession.setValues({ page: 1, filter: "new" });
     ```

5. **`removeValue(key)`**

   - **Purpose**: Remove a specific key from the temporary session.
   - **Example**:
     ```javascript
     ctx.tSession.removeValue("status");
     ```

6. **`delete()`**

   - **Purpose**: Clear all temporary session data for the current user.
   - **Example**:
     ```javascript
     ctx.tSession.delete();
     ```

7. **`getStage()`**

   - **Purpose**: Get the current user’s “stage” from the session, often used for tracking steps in multi-step interactions.
   - **Example**:
     ```javascript
     const stage = ctx.tSession.getStage();
     ```

8. **`clearStage()`**

   - **Purpose**: Clear the current user’s “stage” from the session.
   - **Example**:
     ```javascript
     ctx.tSession.clearStage();
     ```

9. **`setStage(stage)`**
   - **Purpose**: Set a new “stage” value for the user’s session, helpful for managing progress in workflows.
   - **Example**:
     ```javascript
     ctx.tSession.setStage("step1");
     ```
