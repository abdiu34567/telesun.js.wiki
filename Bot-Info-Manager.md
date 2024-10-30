The `BotInfoManager` class helps you manage your bot’s settings and information, such as webhooks, commands, and descriptions, making it easy to customize and interact with your bot.

### Quick Examples

#### Webhook Information

Retrieve current webhook details:

```javascript
bot.on("message", (ctx) => {
  const webHookInfo = ctx.getWebhookInfo();
  console.log(webHookInfo);
});
```

#### Setting Commands

Define bot commands to guide users:

```javascript
bot.on("start", (ctx) => {
  ctx.setMyCommands([
    { command: "start", description: "Start the bot" },
    { command: "help", description: "Get help" },
  ]);
  ctx.reply("Commands set successfully.");
});
```

#### Retrieving Commands

Access the list of set commands:

```javascript
bot.on("help", (ctx) => {
  const commands = ctx.getMyCommands();
  console.log(commands);
});
```

#### Updating Bot’s Name

Set a new name for your bot:

```javascript
bot.on("message", (ctx) => {
  ctx.setMyName({ name: "NewBotName" });
  ctx.reply("Bot name updated.");
});
```

#### Checking Bot’s Current Name

Retrieve your bot’s current name:

```javascript
bot.on("message", (ctx) => {
  const name = ctx.getMyName();
  ctx.reply(`My current name is: ${name}`);
});
```

#### Setting and Getting the Bot’s Description

Update and retrieve your bot’s description:

```javascript
// Set description
bot.on("message", (ctx) => {
  ctx.setMyDescription({ description: "This is a sample bot." });
  ctx.reply("Bot description updated.");
});

// Get description
bot.on("message", (ctx) => {
  const description = ctx.getMyDescription();
  ctx.reply(`My description is: ${description}`);
});
```

### Overview of Key Methods

- **`getWebhookInfo`**: Get current webhook details.
- **`setMyCommands` / `getMyCommands`**: Manage commands available to users.
- **`setMyName` / `getMyName`**: Change and retrieve the bot’s name.
- **`setMyDescription` / `getMyDescription`**: Update and get the bot’s description.
- **`setMyShortDescription` / `getMyShortDescription`**: Manage a short description.
- **`setMyDefaultAdministratorRights` / `getMyDefaultAdministratorRights`**: Set and view admin rights.
- **`getMe`**: Get basic bot information.
- **`logOut` / `close`**: Log out or close the bot.

These methods provide simple ways to adjust bot settings and manage how users interact with your bot.
