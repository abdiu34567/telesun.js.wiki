This class offers a structured way to manage game-related interactions within your Telegram bot. Below are the methods provided by the `GameManager` and examples of how they can be utilized effectively.

#### Methods Overview

- `sendGame(objParam)`: Sends a game to a chat.
- `setGameScore(objParam)`: Sets the score of a specific user in a game.
- `getGameHighScores(objParam)`: Retrieves the high scores for a game.

### Usage Examples

#### Sending a Game

When you want to send a game to a chat, use the `sendGame` method. You'll need to pass an object with parameters such as the chat ID and the game's short name.

```javascript
bot.on("message", (ctx) => {
  ctx.sendGame({
    chat_id: ctx.chat.id,
    game_short_name: "your_game_short_name"
  });
});
```

#### Setting a Game Score

To update a user's score for a game, utilize the `setGameScore` method. This operation requires parameters like the user ID, score, and optionally the chat ID and message ID if the score is associated with a specific message.

```javascript
// Assuming a command to set a score
bot.on("command", (ctx) => {
  ctx.setGameScore({
    user_id: ctx.from.id,
    score: 10 // Replace with the actual score
    // Optional: chat_id and message_id if the score is for a specific game message
  });
});
```

#### Getting Game High Scores

Retrieving the high scores for a game can be done using the `getGameHighScores` method. This requires the user ID to fetch scores relative to, and optionally, the chat ID and message ID for scores associated with a particular game message.

```javascript
bot.on("command", (ctx) => {
  ctx.getGameHighScores({
    user_id: ctx.from.id
    // Optional: chat_id and message_id to specify the game message
  });
  // Processing and responding with the high scores would go here
  // Note: Since Google Apps Script does not support async/await,
  // you might need to use callbacks or other synchronous patterns.
});
```

### Considerations for Google Apps Script

Since Google Apps Script (GAS) does not natively support asynchronous operations like `async/await`, it's important to structure your bot's operations in a way that complies with GAS's execution model. This might involve using synchronous HTTP requests for sending and receiving data from Telegram's API or structuring your code to work within the confines of Apps Script's event-driven architecture.

### Summary

The `GameManager` provides a convenient way to incorporate Telegram's gaming capabilities into your bot, allowing for engaging and interactive user experiences. By following the examples provided and adhering to the execution constraints of Google Apps Script, you can effectively manage game operations within your Telegram bot.