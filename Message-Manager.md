The `MessageManager` class is designed to facilitate a wide range of message-related operations for a Telegram bot, specifically tailored for use within Google Apps Script runtime environments. This class offers a comprehensive suite of methods for sending, editing, forwarding, and managing messages in various formats, including text, media, and interactive content.

#### Usage Examples

Below are additional examples illustrating how to use the `MessageManager` for various tasks. These examples build upon the simple message reply example provided:

```javascript
bot.on("message", (ctx) => {
   ctx.reply("Hello, there! How can I assist you today?");
});
```

**Replying with HTML and Markdown:**

```javascript
// Replying with HTML
bot.on("message", (ctx) => {
   ctx.replyWithHtml("<b>Hello, bold world!</b>");
});

// Replying with Markdown
bot.on("message", (ctx) => {
   ctx.replyWithMarkdown("*Hello, markdown world!*");
});
```

**Sending Photos, Documents, and More:**

```javascript
// Sending a photo
bot.on("message", (ctx) => {
   const photoUrl = 'https://example.com/photo.jpg';
   ctx.replyWithPhoto(photoUrl, {caption: "Look at this beautiful scenery!"});
});

// Sending a document
bot.on("message", (ctx) => {
   const documentUrl = 'https://example.com/document.pdf';
   ctx.sendDocument({document: documentUrl, caption: "Here is a document for you."});
});

// Sending a location
bot.on("message", (ctx) => {
   ctx.sendLocation({latitude: 48.8584, longitude: 2.2945});
});
```

**Editing Messages:**

```javascript
// Editing a previously sent message's text
bot.on("command", (ctx) => {
   const messageId = ctx.message.message_id;
   const chatId = ctx.message.chat.id;
   ctx.editMessageText({chat_id: chatId, message_id: messageId, text: "Updated message text"});
});
```

**Forwarding and Copying Messages:**

```javascript
// Forwarding a message
bot.on("message", (ctx) => {
   const fromChatId = ctx.message.chat.id;
   const messageId = ctx.message.message_id;
   ctx.forwardMessage({chat_id: "<TARGET_CHAT_ID>", from_chat_id: fromChatId, message_id: messageId});
});

// Copying a message
bot.on("message", (ctx) => {
   const fromChatId = ctx.message.chat.id;
   const messageId = ctx.message.message_id;
   ctx.copyMessage({chat_id: "<TARGET_CHAT_ID>", from_chat_id: fromChatId, message_id: messageId});
});
```

**Managing Chat Actions and Polls:**

```javascript
// Sending a chat action (e.g., typing)
bot.on("message", (ctx) => {
   ctx.sendChatAction({chat_id: ctx.message.chat.id, action: "typing"});
});

// Sending a poll
bot.on("message", (ctx) => {
   ctx.sendPoll({question: "What's your favorite color?", options: ["Red", "Blue", "Green"]});
});
```

#### Note on Google Apps Script Runtime

Given that Google Apps Script does not support asynchronous operations in the same way as other JavaScript environments, all interactions with the Telegram Bot API through this class should be conducted in a synchronous manner. This constraint has been taken into account in the design of the `MessageManager` class to ensure compatibility and ease of use within the Google Apps Script runtime.

### Summary

The `MessageManager` class offers a robust and versatile toolkit for handling messages within a Telegram bot. By leveraging this class, developers can easily implement a wide range of messaging functionalities, from sending and editing messages in various formats to managing interactive content and responses. This documentation aims to provide clear examples and guidance for effectively utilizing the `MessageManager` in your Telegram bot projects, especially within the Google Apps Script environment.