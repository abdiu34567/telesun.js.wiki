## Telesun Context Object

The Context Object (`ctx`) is at the core of Telesun’s framework, allowing you to manage interactions with users, handle messages, and perform operations across Google Sheets, session management, and the Telegram API. Here’s a simplified guide to help you get started.

### Quick Start Example

```javascript
telesun.on("message", (ctx) => {
  ctx.reply("Welcome to the bot!");
});
```

---

### Key Functional Categories

#### 1. **Update Management**

Handle various update types from Telegram:

```javascript
telesun.on("message", (ctx) => {
  const message = ctx.message; // Accesses the current message
  ctx.reply(`Received message: ${message.text}`);
});
```

- **Update Types**: `ctx.update`, `ctx.chat`, `ctx.userId`, etc.

#### 2. **Callback Queries**

For handling interactive callback buttons:

```javascript
telesun.on("callback_query", (ctx) => {
  ctx.answerCallbackQuery("Button clicked!");
});
```

#### 3. **Inline Queries**

To handle search-like queries:

```javascript
telesun.on("inline_query", (ctx) => {
  ctx.answerInlineQuery(ctx.inlineQuery.id, []);
});
```

#### 4. **Bot Information**

Manage and retrieve bot details:

```javascript
ctx.getMyCommands(); // Retrieves the bot's set commands
```

#### 5. **Sticker Management**

Send and manage stickers:

```javascript
ctx.sendSticker("<sticker_id>");
```

#### 6. **Forum Management**

Control forum-related actions, useful for groups:

```javascript
ctx.createForumTopic("Discussion");
```

#### 7. **File Management**

Retrieve files and user profile photos:

```javascript
ctx.getUserProfilePhotos(ctx.userId);
```

#### 8. **Game Management**

Create and manage games within Telegram:

```javascript
ctx.sendGame("<game_short_name>");
```

#### 9. **Payments**

Create invoices and manage payments:

```javascript
ctx.sendInvoice(
  "<chat_id>",
  "Product Name",
  "Description",
  "Payload",
  "<provider_token>",
  "<currency>",
  "<prices>"
);
```

#### 10. **Chat Management**

Handle chat settings, permissions, and invitations:

```javascript
ctx.setChatTitle("New Chat Title");
```

#### 11. **Message Management**

Send, edit, and delete messages with ease:

```javascript
ctx.sendMessage("Hello, world!");
ctx.replyWithPhoto("<photo_url>");
ctx.deleteMessage(ctx.messageId);
```

---

### Google Sheets as a Database

Easily integrate Google Sheets as a backend database for your bot:

```javascript
const sheet = ctx.sheet("Sheet1");
sheet.appendRow(["User1", "Action1"]);
```

**Common Sheet Methods:**

- **appendRow**: Add new data to the sheet.
- **clear**: Remove all data from the sheet.
- **findOne**: Search for a specific entry.

---

### Session Management

#### Temporary Session

Store short-lived data using temporary sessions:

```javascript
ctx.tSession.setValue("tempKey", "tempValue");
```

#### Permanent Session

For data that needs to persist longer:

```javascript
ctx.pSession.setValue("permKey", "permValue");
```

---

### Cache Management

Temporary and permanent caches for quick-access data:

```javascript
// Temporary cache
ctx.tCache.setValue("cacheKey", "cacheValue");

// Permanent cache
ctx.pCache.setValue("permCacheKey", "permCacheValue");
```

---

### Additional Example

Here’s a simple bot setup that uses some of the core methods to manage messages and sessions:

```javascript
const telesun = new Telesun({
  telegram: "<your_bot_token>",
  tmemory: CacheService.getScriptCache(),
  pmemory: PropertiesService.getScriptProperties(),
});

telesun.on("message", (ctx) => {
  // Greet the user
  ctx.reply("Welcome! How can I assist you today?");

  // Set a temporary session value
  ctx.tSession.setValue("lastMessage", ctx.message.text);

  // Access Google Sheets
  const sheet = ctx.sheet("UserLogs");
  sheet.appendRow([ctx.userId, ctx.message.text]);
});
```
