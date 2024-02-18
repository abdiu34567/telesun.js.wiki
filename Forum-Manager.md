The `ForumManager` class is designed to facilitate interactions with forum topics, allowing for a wide range of operations that are crucial for managing a community or discussion forum via a Telegram bot.

#### Usage Examples

Below are detailed examples of how to use the `ForumManager` class methods within your bot's event listeners:

**Creating a Forum Topic**

```javascript
bot.on("message", (ctx) => {
   ctx.createForumTopic({
       chat_id: ctx.chat().id,
       name: "News",
       // Additional parameters as needed
   });
});
```

**Editing a Forum Topic**

```javascript
bot.on("message", (ctx) => {
   ctx.editForumTopic({
       chat_id: ctx.chat().id,
       message_thread_id: 455,
       // Additional parameters for editing
   });
});
```

**Closing a Forum Topic**

```javascript
bot.on("message", (ctx) => {
   ctx.closeForumTopic({
       chat_id: ctx.chat().id,
       message_thread_id: 455,
   });
});
```

**Reopening a Forum Topic**

```javascript
bot.on("message", (ctx) => {
   ctx.reopenForumTopic({
       chat_id: ctx.chat().id,
       message_thread_id: 455,
   });
});
```

**Deleting a Forum Topic**

```javascript
bot.on("message", (ctx) => {
   ctx.deleteForumTopic({
       chat_id: ctx.chat().id,
       message_thread_id: 455,
   });
});
```

**Hiding and Unhiding a General Forum Topic**

```javascript
// Hiding a general forum topic
bot.on("message", (ctx) => {
   ctx.hideGeneralForumTopic({
        chat_id: ctx.chat().id,
   });
});

// Unhiding a general forum topic
bot.on("message", (ctx) => {
   ctx.unhideGeneralForumTopic({
       chat_id: ctx.chat().id,
   });
});
```

**Unpinning All Messages in a Forum Topic**

```javascript
bot.on("message", (ctx) => {
   ctx.unpinAllForumTopicMessages({
       chat_id: ctx.chat().id,
   });
});
```