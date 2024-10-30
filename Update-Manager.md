## Update Manager

The Update Manager in Telesun lets your bot respond to various types of user interactions, from basic messages to complex queries and payments. It helps handle every kind of interaction your bot might receive, making it easy to respond with the right actions.

### Basic Usage Example

Here’s a quick example of using the Update Manager to echo any received message:

```javascript
bot.text((ctx) => {
  const text = ctx.update.message.text;
  ctx.reply(text); // Replies with the same text
});
```

### Types of Updates You Can Handle

The Update Manager includes methods to handle different types of updates, allowing your bot to interact with users in various ways:

- **`messageUpdate`**: Handles new messages from users.
- **`editedMessageUpdate`**: Detects when a user edits their message.
- **`inlineQueryUpdate`**: Processes user searches within inline queries.
- **`callbackQueryUpdate`**: Responds to button clicks within inline keyboards.
- **`pollUpdate`**: Manages polls created by the bot.
- **`pollAnswerUpdate`**: Responds when a user answers a poll.
- **`chatJoinRequestUpdate`**: Handles requests to join a chat.
- **`messageReactionUpdate`**: Detects reactions (like emojis) to messages.

You can also use these helper methods to get specific information from an update:
- **`chatId`**: Retrieves the chat ID.
- **`userId`**: Retrieves the user ID.
- **`messageId`**: Retrieves the message ID.

### Examples for Specific Update Types

Here are a few examples showing how to handle specific updates:

#### Edited Message Update

Reply when a user edits their message.

```javascript
bot.on('edited_message', (ctx) => {
  ctx.reply('I noticed you edited your message!');
});
```

#### Inline Query Update

Handle an inline query from a user, allowing the bot to search and return results.

```javascript
bot.on('inline_query', (ctx) => {
  const query = ctx.inlineQuery.query;
  ctx.answerInlineQuery(/* results */);
});
```

#### Callback Query Update

Respond to a button click in an inline keyboard.

```javascript
bot.on('callback_query', (ctx) => {
  const data = ctx.callbackQuery.data;
  ctx.answerCallbackQuery('Request received!');
});
```

