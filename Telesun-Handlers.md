The Telesun library provides a comprehensive set of handlers to manage interactions and updates from a Telegram bot in an efficient and organized manner. This section outlines the available handlers and their usage within the Telesun framework.

## Overview

Handlers in Telesun are designed to intercept and process different types of updates and events received from Telegram. These include messages, commands, inline queries, callback queries, and more. By registering specific handlers, developers can tailor the bot's responses and behavior to fit their application's needs.

## Usage

Handlers are registered using the Telesun instance. Here's a general structure for registering a handler:

```javascript
const bot = new Telesun('<Your_Bot_Token>');

bot.<HandlerMethod>(<Parameters>, (ctx, next) => {
  // Handler logic here
});
```

### Common Handlers

#### `start(middleware)`
Registers a middleware to handle the `/start` command.

**Parameters:**
- `middleware`: Function - The middleware function to execute when the `/start` command is received.

#### `help(middleware)`
Registers a middleware to handle the `/help` command.

**Parameters:**
- `middleware`: Function - The middleware function to execute when the `/help` command is received.

#### `on(updateType, middleware)`
Listens for specific update types.

**Parameters:**
- `updateType`: String - The type of update to listen for.
- `middleware`: Function - The middleware function to execute when the specified update type is received.

#### `text(middleware)`
Registers a middleware to handle text messages.

**Parameters:**
- `middleware`: Function - The middleware function to execute when a text message is received.

#### `command(command, middleware)`
Registers a middleware for a specific command.

**Parameters:**
- `command`: String - The command to listen for (without the leading `/`).
- `middleware`: Function - The middleware function to execute when the specified command is received.

### Media Handlers

#### `photo(middleware)`
Handles incoming photo messages.

**Parameters:**
- `middleware`: Function - The middleware to process photo messages.

#### `video(middleware)`
Handles incoming video messages.

**Parameters:**
- `middleware`: Function - The middleware to process video messages.

#### `audio(middleware)`
Handles incoming audio messages.

**Parameters:**
- `middleware`: Function - The middleware to process audio messages.

#### `document(middleware)`
Handles incoming document messages.

**Parameters:**
- `middleware`: Function - The middleware to process document messages.

### Advanced Handlers

#### `action(action, middleware)`
Registers a middleware for callback queries with specific data.

**Parameters:**
- `action`: String - The action data to listen for in callback queries.
- `middleware`: Function - The middleware function to execute when a matching callback query is received.

#### `hears(text, middleware)`
Listens for messages that match a specified text or regular expression.

**Parameters:**
- `text`: String|RegExp - The text or regular expression to match against incoming messages.
- `middleware`: Function - The middleware function to execute when a match is found.

### Example

Here's an example of setting up a simple command handler:

```javascript
bot.command('echo', (ctx) => {
  const message = ctx.message.text;
  ctx.reply(`You said: ${message}`);
});
```

## Conclusion

Telesun handlers offer a powerful and flexible way to manage bot interactions. By understanding and utilizing these handlers, developers can create dynamic and responsive Telegram bots tailored to their specific needs.

--- 

This template provides a starting point for documenting the handlers in your Telesun library. Be sure to include examples and detailed explanations for each handler to assist developers in implementing your library effectively.
