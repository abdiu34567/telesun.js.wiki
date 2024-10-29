### Permanent Session Manager

The `PermanentSessionManager` in Telesun helps store and retrieve user-specific data for each bot session. Below are the main methods and examples of how to use them.

#### Example of Setting Up Telesun with `pSession` Access

```javascript
const telesun = new Telesun.config({
  telegram: "YOUR_TELEGRAM_TOKEN",
  pmemory: PropertiesService.getScriptProperties(),
});

telesun.on("message", (ctx) => {
  // Store user session data
  ctx.pSession.setValue("id", "2232");
});
```

### Key Methods in PermanentSessionManager

1. **`getSession()`**

   - **Purpose**: Retrieve the current session data for a user.
   - **Example**:
     ```javascript
     const sessionData = ctx.pSession.getSession();
     ```

2. **`getValue(key)`**

   - **Purpose**: Retrieve a specific value from the user's session.
   - **Example**:
     ```javascript
     const userId = ctx.pSession.getValue("id");
     ```

3. **`setValue(key, value)`**

   - **Purpose**: Store a key-value pair in the user’s session.
   - **Example**:
     ```javascript
     ctx.pSession.setValue("favoriteColor", "blue");
     ```

4. **`setValues(objectOfKeyValuePairs)`**

   - **Purpose**: Store multiple key-value pairs in the user’s session.
   - **Example**:
     ```javascript
     ctx.pSession.setValues({ age: 25, location: "New York" });
     ```

5. **`removeValue(key)`**

   - **Purpose**: Remove a specific key from the user’s session.
   - **Example**:
     ```javascript
     ctx.pSession.removeValue("favoriteColor");
     ```

6. **`delete()`**
   - **Purpose**: Clear all session data for the current user.
   - **Example**:
     ```javascript
     ctx.pSession.delete();
     ```
