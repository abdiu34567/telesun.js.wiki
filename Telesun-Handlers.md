The Telesun library provides a comprehensive set of handlers to manage interactions and updates from a Telegram bot in an efficient and organized manner. This section outlines the available handlers and their usage within the Telesun framework.

## Overview

Handlers in Telesun are designed to intercept and process different types of updates and events received from Telegram. These include messages, commands, inline queries, callback queries, and more. By registering specific handlers, developers can tailor the bot's responses and behavior to fit their application's needs.

## Usage

Handlers are registered using the Telesun instance. Here's a general structure for registering a handler:

```javascript
const telesun = new Telesun.config({
      telegram: '7172550832:AAEmrWIvLICZn-pAiIdNXbIr1s1P-GsLAVw',
    });

telesun.<HandlerMethod>(<Parameters>, (ctx, next) => {
  // Handler logic here
});
```

### Basic Command Handlers

#### `start(middleware)`
Registers a middleware to handle the `/start` command.

**Parameters:**
- `middleware`: Function - The middleware function to execute when the `/start` command is received.

**Example:**
```javascript
telesun.start((ctx) => {
  ctx.reply('Welcome! How can I assist you today?');
});
```

#### `help(middleware)`
Registers a middleware to handle the `/help` command.

**Parameters:**
- `middleware`: Function - The middleware function to execute when the `/help` command is received.

**Example:**
```javascript
telesun.help((ctx) => {
  ctx.reply('Send /start to begin or /about to learn more about this bot.');
});
```

### `on(updateType, middleware)`

Listens for specific update types, allowing the bot to react to a wide range of Telegram events.

#### Parameters:

- **updateType**: `String` - Specifies the type of update the bot should listen for. The update type must be one of the following:
  - `message` - New incoming message of any kind — text, photo, sticker, etc.
  - `edited_message` - Message that has been edited.
  - `channel_post` - New post in a channel.
  - `edited_channel_post` - Post in a channel that has been edited.
  - `inline_query` - Incoming inline query.
  - `chosen_inline_result` - The result of an inline query that was chosen by a user and sent to their chat partner.
  - `callback_query` - New incoming callback query (usually from inline buttons).
  - `shipping_query` - New incoming shipping query. Only for invoices with flexible price.
  - `pre_checkout_query` - Pre-checkout query. Only for invoices with flexible price.
  - `poll` - New poll state. Can be used to keep track of poll updates.
  - `poll_answer` - A user changed their answer in a non-anonymous poll.
  - `my_chat_member` - Changes in the bot's chat membership status.
  - `chat_member` - Changes in a chat member's status.
  - `chat_join_request` - A request to join a chat has been sent.
  - `message_reaction` - A reaction was added to a message.
  - `message_reaction_count` - The reaction count for a message was updated.
  - `chat_boost` - A chat was boosted.
  - `removed_chat_boost` - A chat boost was removed.

- **middleware**: `Function` - The middleware function that will be executed when an update of the specified type is received. This function can perform various actions based on the update's content, such as sending messages, processing commands, or updating a database.

#### Usage Example:

```javascript
telesun.on('message', (ctx) => {
  // Code to handle new message
  console.log(ctx.message().text);
});

telesun.on('callback_query', (ctx) => {
  // Code to handle callback query
  console.log(ctx.callbackQuery().data);
});

or:

telesun.on(['callback_query', 'message'], (ctx) => {
  console.log(ctx.update);
});
```

This method is essential for making the bot interactive and responsive to user actions and Telegram events. By listening to different update types, developers can create rich, engaging bot experiences.

### Text Handler

#### `text(middleware)`
Registers a middleware to handle text messages.

**Parameters:**
- `middleware`: Function - The middleware function to execute when a text message is received.

**Example:**
```javascript
telesun.text((ctx) => {
  ctx.reply(`You said: ${ctx.message().text}`);
});
```

### Command Handler

#### `command(command, middleware)`
Registers a middleware for a specific command.

**Parameters:**
- `command`: String|RegExp|Array<String> - The command to listen for (without the leading `/`).
- `middleware`: Function - The middleware function to execute when the specified command is received.

**Example:**
```javascript
telesun.command('echo', (ctx) => {
  const msg = ctx.message().text.split(' ').slice(1).join(' ');
  ctx.reply(msg);
});
```

### Media Handlers

#### `photo(middleware)`
Handles incoming photo messages.

**Parameters:**
- `middleware`: Function - The middleware to process photo messages.

**Example:**
```javascript
telesun.photo((ctx) => {
  ctx.reply('Nice photo!');
});
```

#### `video(middleware)`
Handles incoming video messages.

**Parameters:**
- `middleware`: Function - The middleware to process video messages.

**Example:**
```javascript
telesun.video((ctx) => {
  ctx.reply('That’s an interesting video!');
});
```

#### `audio(middleware)`
Handles incoming audio messages.

**Parameters:**
- `middleware`: Function - The middleware to process audio messages.

**Example:**
```javascript
telesun.audio((ctx) => {
  ctx.reply('Listening to your audio...');
});
```

#### `document(middleware)`
Handles incoming document messages.

**Parameters:**
- `middleware`: Function - The middleware to process document messages.

**Example:**
```javascript
telesun.document((ctx) => {
  ctx.reply('Document received. Thank you!');
});
```

### Advanced Handlers

#### `action(action, middleware)`
Registers a middleware for callback queries with specific data.

**Parameters:**
- `action`: String|RegExp|Array<String> - The action data to listen for in callback queries.
- `middleware`: Function - The middleware function to execute when a matching callback query is received.

**Example:**
```javascript
telesun.action('like_photo', (ctx) => {
  ctx.reply('Glad you liked it!');
});
```

#### `hears(text, middleware)`
Listens for messages that match a specified text or regular expression.

**Parameters:**
- `text`: String|RegExp|Array<String> - The text or regular expression to match against incoming messages.
- `middleware`: Function - The middleware function to execute when a match is found.

**Example:**
```javascript
telesun.hears('hello', (ctx) => {
  ctx.reply('Hello! How can I help you?');
});

// Using regular expression
telesun.hears(/weather (\w+)/, (ctx) => {
  const city = ctx.message().text.match[1]; // Capture group from the regex
  ctx.reply(`Looking up weather for ${city}...`);
});
```
