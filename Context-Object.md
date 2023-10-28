## **Context** (`ctx`)

ctx is a Telesun globally passed parametr to callback functions and you can access as [**Bot..**](https://github.com/abdiu34567/telesun.js/wiki/Bot-Methods)

ctx is an `object` containing :

> - `{...}` means optional parameter's

```js
/**
 * @returns full api content of updated message
 */
ctx.api;

/**
 * @returns message content from updated api body
 */
ctx.message;

/**
 * @returns chat content from updated api body
 */
ctx.chat;

/**
 * @returns from content from updated api body
 */
ctx.from;

/**
 * @returns Saved Stage of active user
 */
ctx.getStage();

/**
 * save stage of active user
 * @param {string|number}
 */
ctx.setStage(stage);

/**
 * Remove the stage
 */
ctx.clearStage();

/**
 * A simple method for testing your bot's authentication token
 * @returns basic information about the bot in form of a User object
 *
 */
ctx.getMe();

/**
 * Use this method to log out from the cloud Bot API server before launching the bot locally. You must log out the bot before running it locally, otherwise there is no guarantee that the bot will receive updates. After a successful call, you can immediately log in on a local server, but will not be able to log in back to the cloud Bot API server for 10 minutes. Requires no parameters.
 *
 * @Returns True on success
 */
ctx.logOut();

/**
 * Use this method to close the bot instance before moving it from one local server to another. You need to delete the webhook before calling this method to ensure that the bot isn't launched again after server restart. The method will return error 429 in the first 10 minutes after the bot is launched. Requires no parameters.
 *
 * @Returns True on success
 */
ctx.close();
```

[**sendMessage**](https://core.telegram.org/bots/api#sendmessage)

```js
/**
 * Send a text message.
 */
ctx.sendMessage({
  chat_id: 123456789, // Required: Unique identifier for the chat or channel (e.g., 123456789)
  text: "Hello, World!", // Required: The text message (1-4096 characters) (e.g., "Hello, World!")
  message_thread_id: 987654321, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 987654321)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  parse_mode: "HTML", // Optional: Text formatting mode (e.g., "HTML")
  entities: [
    // Optional: Special text entities (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_web_page_preview: true, // Optional: Disable link previews (e.g., true)
  disable_notification: false, // Optional: Send the message silently (no sound notification) (e.g., false)
  protect_content: true, // Optional: Prevent forwarding and saving the message (e.g., true)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[**forwardMessage**](https://core.telegram.org/bots/api#forwardmessage)

```js
/**
 * Forward a message.
 */
ctx.forwardMessage({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  from_chat_id: "SourceChat", // Unique identifier for the chat where the original message was sent (e.g., 'SourceChat')
  message_id: 12345, // Message identifier in the source chat (e.g., 12345)
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the forwarded message (e.g., false)
});
```

[**copyMessage**](https://core.telegram.org/bots/api#copymessage)

```js
/**
 * Copy a message.
 */
ctx.copyMessage({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  from_chat_id: "SourceChat", // Unique identifier for the chat where the original message was sent (or channel username) (e.g., 'SourceChat')
  message_id: 12345, // Message identifier in the source chat (e.g., 12345)
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  caption: "NewCaption", // Optional: New caption for media (e.g., 'NewCaption')
  parse_mode: "HTML", // Optional: Mode for parsing entities in the new caption (e.g., 'HTML')
  caption_entities: [
    // Optional: Special entities in the new caption (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the copied message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendPhoto](https://core.telegram.org/bots/api#sendphoto)

```js
/**
 * Send a photo.
 */
ctx.sendPhoto({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  photo: "photoFileID", // Photo to send (file_id, HTTP URL, or multipart/form-data) (e.g., 'photoFileID')
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  parse_mode: "HTML", // Optional: Mode for parsing entities in the photo caption (e.g., 'HTML')
  caption: "PhotoCaption", // Optional: Photo caption (0-1024 characters) (e.g., 'PhotoCaption')
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  caption_entities: [
    // Optional: Special entities in the caption (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendAudio](https://core.telegram.org/bots/api#sendaudio)

```js
/**
 * Send an audio file.
 */
ctx.sendAudio({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  audio: "audioFileID", // Audio file to send (file_id, HTTP URL, or multipart/form-data) (e.g., 'audioFileID')
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  caption: "AudioCaption", // Optional: Audio caption (0-1024 characters) (e.g., 'AudioCaption')
  parse_mode: "HTML", // Optional: Mode for parsing entities in the audio caption (e.g., 'HTML')
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  caption_entities: [
    // Optional: Special entities in the caption (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  duration: 180, // Optional: Duration of the audio in seconds (e.g., 180)
  performer: "Artist", // Optional: Performer (e.g., 'Artist')
  title: "Song Title", // Optional: Track name (e.g., 'Song Title')
  thumb: "attach://thumbnail.jpg", // Optional: Thumbnail (if applicable, use "attach://<file_attach_name>") (e.g., 'attach://thumbnail.jpg')
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendDocument](https://core.telegram.org/bots/api#senddocument)

```js
/**
 * Send a document.
 */
ctx.sendDocument({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  document: "documentFileID", // Document file to send (file_id, HTTP URL, or multipart/form-data) (e.g., 'documentFileID')
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  thumb: "attach://thumbnail.jpg", // Optional: Thumbnail (if applicable, use "attach://<file_attach_name>") (e.g., 'attach://thumbnail.jpg')
  caption: "DocumentCaption", // Optional: Document caption (0-1024 characters) (e.g., 'DocumentCaption')
  parse_mode: "HTML", // Optional: Mode for parsing entities in the document caption (e.g., 'HTML')
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  caption_entities: [
    // Optional: Special entities in the caption (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_content_type_detection: false, // Optional: Disable content type detection for files uploaded using multipart/form-data (e.g., false)
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendVideo](https://core.telegram.org/bots/api#sendvideo)

```js
/**
 * Send a video.
 */
ctx.sendVideo({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  video: "videoFileID", // Video file to send (file_id, HTTP URL, or multipart/form-data) (e.g., 'videoFileID')
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  caption: "VideoCaption", // Optional: Video caption (0-1024 characters) (e.g., 'VideoCaption')
  parse_mode: "HTML", // Optional: Mode for parsing entities in the video caption (e.g., 'HTML')
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  duration: 120, // Optional: Duration of the sent video in seconds (e.g., 120)
  width: 640, // Optional: Video width (e.g., 640)
  height: 480, // Optional: Video height (e.g., 480)
  thumb: "attach://thumbnail.jpg", // Optional: Thumbnail (if applicable, use "attach://<file_attach_name>") (e.g., 'attach://thumbnail.jpg')
  caption_entities: [
    // Optional: Special entities in the caption (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  supports_streaming: true, // Optional: Set to true if the video is suitable for streaming (e.g., true)
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendAnimation](https://core.telegram.org/bots/api#sendanimation)

```js
/**
 * Send an animation.
 */
ctx.sendAnimation({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  animation: "animationFileID", // Animation file to send (file_id, HTTP URL, or multipart/form-data) (e.g., 'animationFileID')
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  caption: "AnimationCaption", // Optional: Animation caption (0-1024 characters) (e.g., 'AnimationCaption')
  parse_mode: "HTML", // Optional: Mode for parsing entities in the animation caption (e.g., 'HTML')
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  duration: 10, // Optional: Duration of the sent animation in seconds (e.g., 10)
  width: 320, // Optional: Animation width (e.g., 320)
  height: 240, // Optional: Animation height (e.g., 240)
  thumb: "attach://thumbnail.jpg", // Optional: Thumbnail (if applicable, use "attach://<file_attach_name>") (e.g., 'attach://thumbnail.jpg')
  caption_entities: [
    // Optional: Special entities in the caption (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendVoice](https://core.telegram.org/bots/api#sendvoice)

```js
/**
 * Send a voice message.
 */
ctx.sendVoice({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  voice: "voiceFileID", // Voice file to send (file_id, HTTP URL, or multipart/form-data) (e.g., 'voiceFileID')
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  caption: "VoiceCaption", // Optional: Voice message caption (0-1024 characters) (e.g., 'VoiceCaption')
  parse_mode: "HTML", // Optional: Mode for parsing entities in the voice message caption (e.g., 'HTML')
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  caption_entities: [
    // Optional: Special entities in the caption (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  duration: 30, // Optional: Duration of the voice message in seconds (e.g., 30)
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendVideoNote](https://core.telegram.org/bots/api#sendvideonote)

```js
/**
 * Send a video note.
 */
ctx.sendVideoNote({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  video_note: "videoNoteFileID", // Video note to send (file_id, recommended) (e.g., 'videoNoteFileID')
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  duration: 30, // Optional: Duration of the video note in seconds (e.g., 30)
  length: 240, // Optional: Diameter of the video message (width and height) (e.g., 240)
  thumb: "attach://thumbnail.jpg", // Optional: Thumbnail (if applicable, use "attach://<file_attach_name>") (e.g., 'attach://thumbnail.jpg')
  disable_notification: true, // Optional: Send the message silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[sendMediaGroup](https://core.telegram.org/bots/api#sendmediagroup)

```js
/**
 * Send a media group (album).
 */
ctx.sendMediaGroup({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  media: [
    {
      type: "photo", // Type of media ('photo', 'video', 'audio', or 'document')
      media: "photoFileID1", // Media file to send (file_id) (e.g., 'photoFileID1')
    },
    {
      type: "photo",
      media: "photoFileID2",
    },
    {
      type: "video",
      media: "videoFileID1",
    },
  ],
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  disable_notification: true, // Optional: Send messages silently (no sound notification) (e.g., true)
  protect_content: false, // Optional: Prevent forwarding and saving the sent messages (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the messages even if the replied-to message is not found (e.g., true)
});
```

[sendLocation](https://core.telegram.org/bots/api#sendlocation)

```js
/**
 * Send a location on the map.
 */
ctx.sendLocation({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  latitude: 40.7128, // Latitude of the location (e.g., 40.7128)
  longitude: -74.006, // Longitude of the location (e.g., -74.0060)
  message_thread_id: 9876, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 9876)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  horizontal_accuracy: 100, // Optional: Radius of uncertainty for the location in meters (e.g., 100)
  live_period: 3600, // Optional: Period in seconds for updating the location (e.g., 3600)
  heading: 45, // Optional: Direction in degrees for live locations (e.g., 45)
  proximity_alert_radius: 500, // Optional: Maximum distance for proximity alerts in meters (e.g., 500)
  disable_notification: false, // Optional: Send the message silently (no sound notification) (e.g., false)
  protect_content: false, // Optional: Prevent forwarding and saving the sent message (e.g., false)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[editMessageLiveLocation](https://core.telegram.org/bots/api#editmessagelivelocation)

```js
/**
 * Edit a live location message.
 */
ctx.editMessageLiveLocation({
  chat_id: "TargetChat", // Required: Unique identifier for the target chat or username (e.g., 'TargetChat')
  message_id: 1234, // Required: Identifier of the message to edit (e.g., 1234)
  inline_message_id: "InlineMsgID", // Required if chat_id and message_id are not specified: Identifier of the inline message (e.g., 'InlineMsgID')
  latitude: 40.7128, // Latitude of the new location (e.g., 40.7128)
  longitude: -74.006, // Longitude of the new location (e.g., -74.0060)
  reply_markup: {
    // Optional: New inline keyboard (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  horizontal_accuracy: 100, // Optional: Radius of uncertainty for the location in meters (e.g., 100)
  heading: 45, // Optional: Direction in degrees for user movement (e.g., 45)
  proximity_alert_radius: 500, // Optional: Maximum distance for proximity alerts in meters (e.g., 500)
});
```

[sendGame](https://core.telegram.org/bots/api#sendgame)

```js
/**
 * Send a game to a chat.
 */
ctx.sendGame({
  chat_id: 123456789, // Unique identifier for the target chat (e.g., 123456789)
  game_short_name: "your_game", // Short name of the game (e.g., 'your_game')
  message_thread_id: 987654321, // Optional: Unique identifier for the target message thread (e.g., 987654321)
  disable_notification: true, // Optional: Send the message silently (e.g., true)
  protect_content: true, // Optional: Protect the contents of the sent message (e.g., true)
  reply_to_message_id: 5678, // Optional: If the message is a reply, ID of the original message (e.g., 5678)
  reply_markup: {
    // Optional: Inline keyboard (e.g., { "keyboard": [["Play game_title"]] })
    keyboard: [["Play game_title"]],
  },
});
```

[setGameScore](https://core.telegram.org/bots/api#setgamescore)

```js
/**
 * Set the score of a user in a game message.
 */
ctx.setGameScore({
  user_id: 123456789, // User identifier (e.g., 123456789)
  score: 500, // New score, must be non-negative (e.g., 500)
  force: true, // Optional: Pass true if the high score can decrease (e.g., true)
  disable_edit_message: true, // Optional: Pass true if the game message should not be automatically edited (e.g., true)
  chat_id: 987654321, // Required if inline_message_id is not specified (e.g., 987654321)
  message_id: 5678, // Required if inline_message_id is not specified (e.g., 5678)
  inline_message_id: "abcd", // Required if chat_id and message_id are not specified (e.g., 'abcd')
});
```

[getGameHighScores](https://core.telegram.org/bots/api#getgamehighscores)

```js
/**
 * Get data for high score tables.
 */
ctx.getGameHighScores({
  user_id: 123456789, // Target user id (e.g., 123456789)
  chat_id: 987654321, // Required if inline_message_id is not specified (e.g., 987654321)
  message_id: 5678, // Required if inline_message_id is not specified (e.g., 5678)
  inline_message_id: "abcd", // Required if chat_id and message_id are not specified (e.g., 'abcd')
});
```

[answerInlineQuery](https://core.telegram.org/bots/api#answerinlinequery)

```js
/**
 * Send answers to an inline query.
 */
ctx.answerInlineQuery({
  inline_query_id: "unique_query_id", // Unique identifier for the answered query
  results: [], // An array of results for the inline query (up to 50 results)
  cache_time: 300, // Maximum cache time in seconds (optional, defaults to 300)
  is_personal: true, // Results are cached for the user who sent the query (optional)
  next_offset: "next_page_offset", // Offset for pagination (optional)
  switch_pm_text: "Start a private chat", // Text for the switch button (optional)
  switch_pm_parameter: "start_bot_chat", // Parameter for the /start message (optional)
});
```

[answerWebAppQuery](https://core.telegram.org/bots/api#answerwebappquery)

```js
/**
 * Answer a web app query and send a corresponding message.
 */
ctx.answerWebAppQuery({
  web_app_query_id: "unique_query_id", // Unique identifier for the query to be answered
  result: {
    // Object describing the message to be sent
    chat_id: "target_chat_id", // Unique identifier for the target chat
    message_id: "message_id", // Identifier of the message to be sent
    text: "Your message text", // Text of the message
  },
});
```

[setMyCommands](https://core.telegram.org/bots/api#setmycommands)

```js
/**
 * Set the bot's commands.
 */
ctx.setMyCommands({
  commands: [
    {
      command: "start",
      description: "Start using the bot",
    },
    {
      command: "help",
      description: "Get help and instructions",
    },
    // Add more commands as needed
  ],
  scope: {
    type: "BotCommandScopeDefault", // Scope of users for which the commands are relevant
  },
  language_code: "en", // Language code (optional)
});
```

[stopMessageLiveLocation](https://core.telegram.org/bots/api#stopmessagelivelocation)

```js
/**
 * Stop updating a live location message.
 */
ctx.stopMessageLiveLocation({
  chat_id: 987654321, // Required if inline_message_id is not specified (e.g., 987654321)
  message_id: 5678, // Required if inline_message_id is not specified (e.g., 5678)
  inline_message_id: "abcd", // Required if chat_id and message_id are not specified (e.g., 'abcd')
  reply_markup: {}, // Optional: Object for a new inline keyboard (e.g., {})
});
```

[sendVenue](https://core.telegram.org/bots/api#sendvenue)

```js
/**
 * Send information about a venue.
 */
ctx.sendVenue({
  chat_id: 987654321, // Unique identifier for the target chat or username of the target channel (e.g., 987654321)
  latitude: 12.3456, // Latitude of the venue (e.g., 12.3456)
  longitude: 78.9012, // Longitude of the venue (e.g., 78.9012)
  title: "Sample Venue", // Name of the venue (e.g., 'Sample Venue')
  address: "123 Main St", // Address of the venue (e.g., '123 Main St')
  reply_markup: {}, // Optional: Object for an inline keyboard (e.g., {})
  foursquare_id: "abcd1234", // Optional: Foursquare identifier of the venue (e.g., 'abcd1234')
  foursquare_type: "arts_entertainment/default", // Optional: Foursquare type (e.g., 'arts_entertainment/default')
  google_place_id: "xyz5678", // Optional: Google Places identifier (e.g., 'xyz5678')
  google_place_type: "restaurant", // Optional: Google Places type (e.g., 'restaurant')
  disable_notification: false, // Optional: Send the message silently (e.g., false)
  protect_content: false, // Optional: Protect message contents (e.g., false)
  reply_to_message_id: 1234, // Optional: If it's a reply, ID of the original message (e.g., 1234)
  allow_sending_without_reply: false, // Optional: Send the message without a reply (e.g., false)
});
```

[sendContact](https://core.telegram.org/bots/api#sendcontact)

```js
/**
 * Send a phone contact.
 */
ctx.sendContact({
  chat_id: 987654321, // Unique identifier for the target chat or username of the target channel (e.g., 987654321)
  phone_number: "+1234567890", // Contact's phone number (e.g., '+1234567890')
  first_name: "John", // Contact's first name (e.g., 'John')
  last_name: "Doe", // Optional: Contact's last name (e.g., 'Doe')
  reply_markup: {}, // Optional: Object for an inline keyboard (e.g., {})
  vcard: "BEGIN:VCARD...", // Optional: Additional data in vCard format (e.g., 'BEGIN:VCARD...')
  disable_notification: false, // Optional: Send the message silently (e.g., false)
  protect_content: false, // Optional: Protect message contents (e.g., false)
  reply_to_message_id: 1234, // Optional: If it's a reply, ID of the original message (e.g., 1234)
  allow_sending_without_reply: false, // Optional: Send the message without a reply (e.g., false)
});
```

[sendPoll](https://core.telegram.org/bots/api#sendpoll)

```js
/**
 * Send a native poll.
 */
ctx.sendPoll({
  chat_id: 987654321, // Unique identifier for the target chat or username of the target channel (e.g., 987654321)
  question: "Which color do you prefer?", // Poll question (e.g., 'Which color do you prefer?')
  options: ["Red", "Blue", "Green"], // List of answer options (e.g., ['Red', 'Blue', 'Green'])
  reply_markup: {}, // Optional: Object for an inline keyboard (e.g., {})
  is_anonymous: true, // Optional: Poll needs to be anonymous (e.g., true)
  type: "regular", // Optional: Poll type ('quiz' or 'regular', e.g., 'regular')
  allows_multiple_answers: false, // Optional: Poll allows multiple answers (e.g., false)
  correct_option_id: 0, // Optional: Correct answer option (e.g., 0)
  explanation: "The correct answer is Red.", // Optional: Explanation for quiz mode (e.g., 'The correct answer is Red.')
  explanation_parse_mode: "HTML", // Optional: Mode for parsing entities in explanation (e.g., 'HTML')
  open_period: 300, // Optional: Time the poll will be active (e.g., 300 seconds)
  close_date: 0, // Optional: Unix timestamp to close the poll (e.g., 0)
  is_closed: false, // Optional: Close the poll immediately (e.g., false)
  disable_notification: false, // Optional: Send the message silently (e.g., false)
  protect_content: false, // Optional: Protect message contents (e.g., false)
  reply_to_message_id: 1234, // Optional: If it's a reply, ID of the original message (e.g., 1234)
  allow_sending_without_reply: false, // Optional: Send the message without a reply (e.g., false)
});
```

[sendDice](https://core.telegram.org/bots/api#senddice)

```js
/**
 * Send an animated dice emoji.
 */
ctx.sendDice({
  chat_id: 987654321, // Unique identifier for the target chat or username of the target channel (e.g., 987654321)
  emoji: "🎲", // Optional: Emoji for the dice animation (e.g., '🎲')
  reply_markup: {}, // Optional: Object for an inline keyboard (e.g., {})
  disable_notification: false, // Optional: Send the message silently (e.g., false)
  protect_content: false, // Optional: Protect the message contents (e.g., false)
  reply_to_message_id: 1234, // Optional: If it's a reply, ID of the original message (e.g., 1234)
  allow_sending_without_reply: false, // Optional: Send the message without a reply (e.g., false)
});
```

[sendChatAction](https://core.telegram.org/bots/api#sendchataction)

```js
/**
 * Send a chat action to indicate that something is happening on the bot's side.
 */
ctx.sendChatAction({
  chat_id: 987654321, // Unique identifier for the target chat or username of the target channel (e.g., 987654321)
  action: "typing", // Type of action to broadcast (e.g., 'typing' for text messages)
});
```

[getUserProfilePhotos](https://core.telegram.org/bots/api#getuserprofilephotos)

```js
/**
 * Get a list of profile pictures for a user.
 */
ctx.getUserProfilePhotos({
  user_id: 123456789, // Unique identifier of the target user (e.g., 123456789)
  offset: 0, // Optional: Sequential number of the first photo to be returned (e.g., 0)
  limit: 10, // Optional: Limits the number of photos to be retrieved (e.g., 10)
});
```

[getFile](https://core.telegram.org/bots/api#getfile)

```js
/**
 * Get basic information about a file.
 */
ctx.getFile({
  file_id: "file_id_here", // File identifier to get information about (e.g., 'BQADAgADWwADGIsYBkFglRNMUt98Ag')
});
```

[banChatMember](https://core.telegram.org/bots/api#banchatmember)

```js
/**
 * Ban a user in a group, supergroup, or channel.
 */
ctx.banChatMember({
  chat_id: "chat_id_here", // Unique identifier for the target group, supergroup, or channel (e.g., -100123456789)
  user_id: "user_id_here", // Unique identifier of the target user (e.g., 123456789)
  until_date: "unix_timestamp", // Date when the user will be unbanned, Unix time (optional)
  revoke_messages: true, // Pass True to delete all messages from the chat for the user that is being removed (optional)
});
```

[unbanChatMember](https://core.telegram.org/bots/api#unbanchatmember)

```js
/**
 * Unban a previously banned user in a supergroup or channel.
 */
ctx.unbanChatMember({
  chat_id: "chat_id_here", // Unique identifier for the target supergroup or channel (e.g., -100123456789)
  user_id: "user_id_here", // Unique identifier of the target user (optional)
  only_if_banned: true, // Do nothing if the user is not banned (optional)
});
```

[restrictChatMember](https://core.telegram.org/bots/api#restrictchatmember)

```js
/**
 * Restrict a user in a supergroup.
 */
ctx.restrictChatMember({
  chat_id: "chat_id_here", // Unique identifier for the target supergroup (e.g., -100123456789)
  user_id: "user_id_here", // Unique identifier of the target user
  permissions: {
    can_send_messages: false, // Allow sending messages
    can_send_media_messages: false, // Allow sending media messages
    can_send_polls: false, // Allow sending polls
    can_send_other_messages: false, // Allow sending other messages
    can_add_web_page_previews: false, // Allow adding web page previews
    can_change_info: false, // Allow changing group info
    can_invite_users: false, // Allow inviting new users
    can_pin_messages: false, // Allow pinning messages
  },
  until_date: 0, // Date when restrictions will be lifted for the user (optional)
});
```

[promoteChatMember](https://core.telegram.org/bots/api#promotechatmember)

```js
/**
 * Promote or demote a user in a supergroup or channel.
 */
ctx.promoteChatMember({
  chat_id: "chat_id_here", // Unique identifier for the target supergroup or channel (e.g., -100123456789)
  user_id: "user_id_here", // Unique identifier of the target user
  is_anonymous: false, // Set to true if the administrator's presence in the chat is hidden
  can_manage_chat: true, // Set to true to allow access to various administrator privileges
  can_post_messages: true, // Set to true to allow creating channel posts (channels only)
  can_edit_messages: true, // Set to true to allow editing messages of other users and pinning messages (channels only)
  can_delete_messages: true, // Set to true to allow deleting messages of other users
  can_manage_video_chats: true, // Set to true to allow managing video chats
  can_restrict_members: true, // Set to true to allow restricting, banning, or unbanning chat members
  can_promote_members: true, // Set to true to allow adding or demoting administrators
  can_change_info: true, // Set to true to allow changing chat settings
  can_invite_users: true, // Set to true to allow inviting new users to the chat
  can_pin_messages: true, // Set to true to allow pinning messages (supergroups only)
  can_manage_topics: true, // Set to true to allow creating, renaming, closing, and reopening forum topics (supergroups only)
});
```

[setChatAdministratorCustomTitle](https://core.telegram.org/bots/api#setchatadministratorcustomtitle)

```js
/**
 * Set a custom title for an administrator in a supergroup promoted by the bot.
 */
ctx.setChatAdministratorCustomTitle({
  chat_id: "chat_id_here", // Unique identifier for the target supergroup (e.g., -100123456789)
  user_id: "user_id_here", // Unique identifier of the target user
  custom_title: "New Custom Title", // New custom title for the administrator (0-16 characters, no emojis)
});
```

[banChatSenderChat](https://core.telegram.org/bots/api#banchatsenderchat)

```js
/**
 * Ban a channel chat sender chat in a supergroup or channel.
 */
ctx.banChatSenderChat({
  chat_id: "chat_id_here", // Unique identifier for the target supergroup or channel (e.g., -100123456789)
  sender_chat_id: "sender_chat_id_here", // Unique identifier of the target sender chat
});
```

[unbanChatSenderChat](https://core.telegram.org/bots/api#unbanchatsenderchat)

```js
/**
 * Unban a previously banned channel chat sender chat in a supergroup or channel.
 */
ctx.unbanChatSenderChat({
  chat_id: "chat_id_here", // Unique identifier for the target supergroup or channel (e.g., -100123456789)
  sender_chat_id: "sender_chat_id_here", // Unique identifier of the target sender chat
});
```

[setChatPermissions](https://core.telegram.org/bots/api#setchatpermissions)

```js
/**
 * Set default chat permissions for all members.
 */
ctx.setChatPermissions({
  chat_id: "chat_id_here", // Unique identifier for the target group or supergroup (e.g., -100123456789)
  permissions: {
    can_send_messages: true, // Allow sending messages
    can_send_media_messages: true, // Allow sending media messages (photos, videos)
    can_send_polls: true, // Allow sending polls
    can_send_other_messages: true, // Allow sending other messages (voice, documents, etc.)
    can_add_web_page_previews: true, // Allow adding web page previews to messages
    can_change_info: true, // Allow changing group information
    can_invite_users: true, // Allow inviting new users
    can_pin_messages: true, // Allow pinning messages
  },
});
```

[exportChatInviteLink](https://core.telegram.org/bots/api#exportchatinvitelink)

```js
/**
 * Generate a new primary invite link for a chat.
 */
ctx.exportChatInviteLink({
  chat_id: "your_chat_id", // Unique identifier for the target chat or username of the target channel
});
```

[createChatInviteLink](https://core.telegram.org/bots/api#createchatinvitelink)

```js
/**
 * Create an additional invite link for a chat.
 */
ctx.createChatInviteLink({
  chat_id: "your_chat_id", // Unique identifier for the target chat or username of the target channel
  name: "custom_link_name", // Optional: Invite link name (0-32 characters)
  expire_date: 1679325600, // Optional: Unix timestamp for link expiration
  member_limit: 100, // Optional: Maximum number of members via this link (1-99999)
  creates_join_request: false, // Optional: True if users need approval to join via the link
});
```

[editChatInviteLink](https://core.telegram.org/bots/api#editchatinvitelink)

```js
/**
 * Edit a chat invite link.
 */
ctx.editChatInviteLink({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  invite_link: "InviteLinkToEdit", // The invite link to edit (e.g., 'InviteLinkToEdit')
  name: "NewLinkName", // Optional: Invite link name (0-32 characters) (e.g., 'NewLinkName')
  expire_date: 1679788800, // Optional: Unix timestamp for link expiration (e.g., 1679788800)
  member_limit: 100, // Optional: Maximum number of simultaneous members (1-99999) (e.g., 100)
  creates_join_request: true, // Optional: Users joining need admin approval (True/False) (e.g., true)
});
```

[revokeChatInviteLink](https://core.telegram.org/bots/api#revokechatinvitelink)

```js
/**
 * Revoke a chat invite link.
 */
ctx.revokeChatInviteLink({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  invite_link: "InviteLinkToRevoke", // The invite link to revoke (e.g., 'InviteLinkToRevoke')
});
```

[approveChatJoinRequest](https://core.telegram.org/bots/api#approvechatjoinrequest)

```js
/**
 * Approve a chat join request.
 */
ctx.approveChatJoinRequest({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  user_id: 12345, // Unique identifier of the target user (e.g., 12345)
});
```

[declineChatJoinRequest](https://core.telegram.org/bots/api#declinechatjoinrequest)

```js
/**
 * Decline a chat join request.
 */
ctx.declineChatJoinRequest({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  user_id: 12345, // Unique identifier of the target user (e.g., 12345)
});
```

[setChatPhoto](https://core.telegram.org/bots/api#setchatphoto)

```js
/**
 * Set a new chat profile photo.
 */
ctx.setChatPhoto({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  photo: "PhotoMultipartFormData", // New chat photo, uploaded using multipart/form-data (e.g., 'PhotoMultipartFormData')
});
```

[deleteChatPhoto](https://core.telegram.org/bots/api#deletechatphoto)

```js
/**
 * Delete the chat photo.
 */
ctx.deleteChatPhoto({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
});
```

[setChatTitle](https://core.telegram.org/bots/api#setchattitle)

```js
/**
 * Change the chat title.
 */
ctx.setChatTitle({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  title: "NewChatTitle", // New chat title, 1-255 characters (e.g., 'NewChatTitle')
});
```

[setChatDescription](https://core.telegram.org/bots/api#setchatdescription)

```js
/**
 * Change the chat description.
 */
ctx.setChatDescription({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  description: "NewDescription", // New chat description, 0-255 characters (e.g., 'NewDescription')
});
```

[pinChatMessage](https://core.telegram.org/bots/api#pinchatmessage)

```js
/**
 * Pin a chat message.
 */
ctx.pinChatMessage({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  message_id: 123, // Identifier of a message to pin (e.g., 123)
  disable_notification: true, // Pass True to not send a notification (e.g., true)
});
```

[unpinChatMessage](https://core.telegram.org/bots/api#unpinchatmessage)

```js
/**
 * Unpin a chat message.
 */
ctx.unpinChatMessage({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  message_id: 123, // Identifier of a message to unpin (e.g., 123)
});
```

[unpinAllChatMessages](https://core.telegram.org/bots/api#unpinallchatmessages)

```js
/**
 * Clear the list of pinned messages in a chat.
 */
ctx.unpinAllChatMessages({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
});
```

[leaveChat](https://core.telegram.org/bots/api#unpinallchatmessages)

```js
/**
 * Make your bot leave a group, supergroup, or channel.
 */
ctx.leaveChat({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
});
```

[getChat](https://core.telegram.org/bots/api#getchat)

```js
/**
 * Get up-to-date information about a chat.
 */
ctx.getChat({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
});
```

[getChatAdministrators](https://core.telegram.org/bots/api#getchatadministrators)

```js
/**
 * Get a list of administrators in a chat (excluding bots).
 */
ctx.getChatAdministrators({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
});
```

[getChatMemberCount](https://core.telegram.org/bots/api#getchatmembercount)

```js
/**
 * Get the number of members in a chat.
 */
ctx.getChatMemberCount({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
});
```

[getChatMember](https://core.telegram.org/bots/api#getchatmember)

```js
/**
 * Get information about a member of a chat.
 */
ctx.getChatMember({
  chat_id: "TargetChat", // Unique identifier for the target chat or username (e.g., 'TargetChat')
  user_id: 123456789, // Unique identifier of the target user
});
```

[setChatStickerSet](https://core.telegram.org/bots/api#setchatstickerset)

```js
/**
 * Set a new group sticker set for a supergroup.
 */
ctx.setChatStickerSet({
  chat_id: "TargetSupergroup", // Unique identifier for the target supergroup or username (e.g., 'TargetSupergroup')
  sticker_set_name: "YourStickerSetName", // Name of the sticker set to be set as the group sticker set
});
```

[deleteChatStickerSet](https://core.telegram.org/bots/api#deletechatstickerset)

```js
/**
 * Delete a group sticker set from a supergroup.
 */
ctx.deleteChatStickerSet({
  chat_id: "TargetSupergroup", // Unique identifier for the target supergroup or username (e.g., 'TargetSupergroup')
});
```

[answerCallbackQuery](https://core.telegram.org/bots/api#answercallbackquery)

```js
/**
 * Send answers to callback queries.
 */
ctx.answerCallbackQuery({
  callback_query_id: "YourCallbackQueryID", // Unique identifier for the query to be answered
  text: "Your response text", // Text of the notification (optional)
  show_alert: false, // If True, an alert will be shown instead of a notification (optional)
  url: "https://example.com", // URL to open by the user's client (optional)
  cache_time: 0, // Maximum time for client-side caching (optional)
});
```

[deleteMyCommands](https://core.telegram.org/bots/api#deletemycommands)

```js
/**
 * Delete the bot's commands for the given scope and user language.
 */
ctx.deleteMyCommands({
  scope: {
    type: "scope_type", // Replace with the desired scope type, e.g., 'chat' or 'user'
    chat_id: "your_chat_id", // Replace with the chat ID
    user_id: "your_user_id", // Replace with the user ID
  },
  language_code: "your_language_code", // Replace with the two-letter ISO 639-1 language code (optional)
});
```

[getMyCommands](https://core.telegram.org/bots/api#getmycommands)

```js
/**
 * Get the current list of bot commands.
 */
ctx.getMyCommands({
  scope: "BotCommandScopeDefault", // Optional: Scope of users (e.g., 'BotCommandScopeDefault')
  language_code: "en", // Optional: Language code (e.g., 'en')
});
```

[setChatMenuButton](https://core.telegram.org/bots/api#setchatmenubutton)

```js
/**
 * Change the bot's menu button in a private chat or the default menu button.
 */
ctx.setChatMenuButton({
  chat_id: 12345, // Optional: Unique identifier for the target private chat (e.g., 12345)
  menu_button: "MenuButtonDefault", // Optional: Object for the bot's new menu button (e.g., 'MenuButtonDefault')
});
```

[getChatMenuButton](https://core.telegram.org/bots/api#getchatmenubutton)

```js
/**
 * Get the current value of the bot's menu button in a private chat or the default menu button.
 */
ctx.getChatMenuButton({
  chat_id: 12345, // Optional: Unique identifier for the target private chat (e.g., 12345)
});
```

[setMyDefaultAdministratorRights](https://core.telegram.org/bots/api#setmydefaultadministratorrights)

```js
/**
 * Change the default administrator rights requested by the bot.
 */
ctx.setMyDefaultAdministratorRights({
  rights: {
    can_manage_messages: true, // Example: Set permission to manage messages
    can_manage_chat: false, // Example: Remove permission to manage the chat
  },
  for_channels: true, // Optional: Change the rights for channels (e.g., true)
});
```

[getMyDefaultAdministratorRights](https://core.telegram.org/bots/api#getmydefaultadministratorrights)

```js
  /**
 * Get the current default administrator rights of the bot.
 */
ctx.getMyDefaultAdministratorRights({
  for_channels: true             // Optional: Get default administrator rights for channels (e.g., true)
});

  ctx.getMyDefaultAdministratorRights({...})
```

[sendInvoice](https://core.telegram.org/bots/api#sendinvoice)

```js
/**
 * Send an invoice.
 */
ctx.sendInvoice({
  chat_id: 123456789, // Unique identifier for the target chat or username of the target channel
  title: "Product Name", // Product name (1-32 characters)
  description: "Product Description", // Product description (1-255 characters)
  payload: "invoice_payload", // Bot-defined invoice payload (1-128 bytes)
  provider_token: "provider_token", // Payment provider token obtained via @BotFather
  currency: "USD", // Three-letter ISO 4217 currency code
  // Optional fields:
  prices: [
    {
      // List of components (e.g., product price, tax, discount, etc.)
      label: "Product", // Label for the price component
      amount: 10000, // Price amount in the smallest unit of the currency
    },
  ],
  reply_markup: {
    // Inline keyboard for the invoice
    inline_keyboard: [
      [
        { text: "Pay", pay: true }, // A Pay button in the keyboard
      ],
    ],
  },
  max_tip_amount: 500, // The maximum accepted amount for tips (in the smallest units of the currency)
  suggested_tip_amounts: [100, 200], // Array of suggested tip amounts
  start_parameter: "invoice_start", // Unique deep-linking parameter
  provider_data: "provider_data", // Data about the invoice shared with the payment provider
  photo_url: "https://example.com/product.jpg", // URL of the product photo
  photo_size: 12345, // Photo size in bytes
  photo_width: 640, // Photo width
  photo_height: 480, // Photo height
  need_name: true, // Require the user's full name
  need_phone_number: true, // Require the user's phone number
  need_email: true, // Require the user's email address
  need_shipping_address: true, // Require the user's shipping address
  send_phone_number_to_provider: true, // Send the user's phone number to the provider
  send_email_to_provider: true, // Send the user's email address to the provider
  is_flexible: true, // The final price depends on the shipping method
  disable_notification: false, // Send the message with notification
  protect_content: false, // Protect the contents of the sent message
  reply_to_message_id: 987654321, // If the message is a reply, ID of the original message
  allow_sending_without_reply: true, // Send the message even if the specified replied-to message is not found
});
```

[createInvoiceLink](https://core.telegram.org/bots/api#function)

```js
/**
 * Create an invoice link.
 */
ctx.createInvoiceLink({
  title: "Product Name", // Product name (1-32 characters)
  description: "Product Description", // Product description (1-255 characters)
  payload: "invoice_payload", // Bot-defined invoice payload (1-128 bytes)
  provider_token: "provider_token", // Payment provider token obtained via @BotFather
  currency: "USD", // Three-letter ISO 4217 currency code
  prices: [
    {
      // List of components (e.g., product price, tax, discount, etc.)
      label: "Product", // Label for the price component
      amount: 10000, // Price amount in the smallest unit of the currency
    },
  ],
  // Optional fields:
  max_tip_amount: 500, // The maximum accepted amount for tips (in the smallest units of the currency)
  suggested_tip_amounts: [100, 200], // Array of suggested tip amounts
  provider_data: "provider_data", // Data about the invoice shared with the payment provider
  photo_url: "https://example.com/product.jpg", // URL of the product photo
  photo_size: 12345, // Photo size in bytes
  photo_width: 640, // Photo width
  photo_height: 480, // Photo height
  need_name: true, // Require the user's full name
  need_phone_number: true, // Require the user's phone number
  need_email: true, // Require the user's email address
  need_shipping_address: true, // Require the user's shipping address
  send_phone_number_to_provider: true, // Send the user's phone number to the provider
  send_email_to_provider: true, // Send the user's email address to the provider
  is_flexible: true, // The final price depends on the shipping method
});
```

[answerShippingQuery](https://core.telegram.org/bots/api#answershippingquery)

```js
/**
 * Reply to a shipping query.
 */
ctx.answerShippingQuery({
  shipping_query_id: "unique_query_id", // Unique identifier for the query to be answered
  ok: true, // Pass True if delivery to the specified address is possible
  // Optional fields:
  shipping_options: [
    {
      // Required if 'ok' is True. An array of available shipping options
      id: "option_1", // Unique identifier for the shipping option
      title: "Option 1", // Title of the shipping option
      prices: [
        {
          // List of components (e.g., product price, tax, discount, etc.)
          label: "Shipping", // Label for the price component
          amount: 1000, // Price amount in the smallest unit of the currency
        },
      ],
    },
  ],
  error_message: "Sorry, delivery is unavailable", // Required if 'ok' is False. Error message explaining the issue
});
```

[answerPreCheckoutQuery](https://core.telegram.org/bots/api#answerprecheckoutquery)

```js
/**
 * Respond to a pre-checkout query.
 */
ctx.answerPreCheckoutQuery({
  pre_checkout_query_id: "unique_query_id", // Unique identifier for the query to be answered
  ok: true, // Specify True if everything is alright
  // Optional field:
  error_message: "Sorry, payment failed", // Required if 'ok' is False. Error message explaining the issue
});
```

```js
/**
 * Reply to a message.
 */
ctx.reply("Hello, World!", {
  message_thread_id: 987654321, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 987654321)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  parse_mode: "HTML", // Optional: Text formatting mode (e.g., "HTML")
  entities: [
    // Optional: Special text entities (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_web_page_preview: true, // Optional: Disable link previews (e.g., true)
  disable_notification: false, // Optional: Send the message silently (no sound notification) (e.g., false)
  protect_content: true, // Optional: Prevent forwarding and saving the message (e.g., true)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

```js
/**
 * Edit a text or game message.
 * If successful, the edited Message is returned (for non-inline messages), otherwise True is returned.
 */
ctx.replyWithEditedMessage("New text message", {
  inline_message_id: "12345678", // Required if chat_id and message_id are not specified (e.g., "12345678")
  text: "Updated text", // New text of the message (1-4096 characters) (e.g., "Updated text")
  parse_mode: "Markdown", // Optional: Text formatting mode (e.g., "Markdown")
  reply_markup: {
    // Optional: Custom inline keyboard (e.g., { "inline_keyboard": [["Option 1", "Option 2"]] })
    inline_keyboard: [["Option 1", "Option 2"]],
  },
  entities: [
    // Optional: Special text entities (e.g., [{ "type": "bold", "offset": 0, "length": 5 }])
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_web_page_preview: true, // Optional: Disable link previews (e.g., true)
});
```

```js
/**
 * Reply with an HTML-formatted message.
 */
ctx.replyWithHtml("Your HTML message goes here", {
  message_thread_id: 987654321, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 987654321)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  entities: [
    // Optional: Special text entities (e.g., { type: "bold", offset: 0, length: 5 })
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_web_page_preview: true, // Optional: Disable link previews (e.g., true)
  disable_notification: false, // Optional: Send the message silently (no sound notification) (e.g., false)
  protect_content: true, // Optional: Prevent forwarding and saving the message (e.g., true)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

```js
/**
 * Reply with a Markdown-formatted message.
 */
ctx.replyWithMarkdown("Your Markdown message goes here", {
  message_thread_id: 987654321, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 987654321)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  entities: [
    // Optional: Special text entities (e.g., { type: "bold", offset: 0, length: 5 })
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_web_page_preview: true, // Optional: Disable link previews (e.g., true)
  disable_notification: false, // Optional: Send the message silently (no sound notification) (e.g., false)
  protect_content: true, // Optional: Prevent forwarding and saving the message (e.g., true)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

```js
/**
 * Reply with a photo.
 */
ctx.replyWithPhoto("photo_file_id_or_url", {
  message_thread_id: 987654321, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 987654321)
  parse_mode: "Markdown", // Optional: Mode for parsing entities in the photo caption (e.g., "Markdown")
  caption: "A beautiful photo", // Optional: Photo caption (0-1024 characters) (e.g., "A beautiful photo")
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  caption_entities: [
    // Optional: Special text entities for the caption (e.g., { type: "bold", offset: 0, length: 5 })
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_notification: false, // Optional: Send the message silently (no sound notification) (e.g., false)
  protect_content: true, // Optional: Prevent forwarding and saving the message (e.g., true)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

```js
/**
 * Show a chat action.
 */
ctx.replyWithChatAction("typing");
```

[sendSticker](https://core.telegram.org/bots/api#sendsticker)

```js
/**
 * Send a sticker.
 */
ctx.sendSticker({
  chat_id: 123456789, // Unique identifier for the chat or channel (e.g., 123456789)
  sticker: "sticker_file_id", // Sticker to send (file_id or URL) (e.g., "sticker_file_id" or "https://example.com/sticker.webp")
  message_thread_id: 987654321, // Optional: Unique identifier for forum topics (for supergroups) (e.g., 987654321)
  reply_markup: {
    // Optional: Custom keyboard or user instructions (e.g., { "keyboard": [["Option 1", "Option 2"]] })
    keyboard: [["Option 1", "Option 2"]],
  },
  disable_notification: false, // Optional: Send the message silently (no sound notification) (e.g., false)
  protect_content: true, // Optional: Prevent forwarding and saving the message (e.g., true)
  reply_to_message_id: 1234, // Optional: ID of the original message if it's a reply (e.g., 1234)
  allow_sending_without_reply: true, // Optional: Send the message even if the replied-to message is not found (e.g., true)
});
```

[getStickerSet](https://core.telegram.org/bots/api#getstickerset)

```js
/**
 * Get a sticker set by name.
 */
ctx.getStickerSet({ name: "sticker_set_name" });
```

[getCustomEmojiStickers](https://core.telegram.org/bots/api#getcustomemojistickers)

```js
/**
 * Get information about custom emoji stickers by their identifiers.
 */
ctx.getCustomEmojiStickers({ custom_emoji_ids: ["emoji_id_1", "emoji_id_2"] });
```

[uploadStickerFile](https://core.telegram.org/bots/api#uploadstickerfile)

```js
/**
 * Upload a .PNG file for sticker creation.
 */
ctx.uploadStickerFile({ user_id: 12345, png_sticker: "file_path_or_url.png" });
```

[createNewStickerSet](https://core.telegram.org/bots/api#createnewstickerset)

```js
/**
 * Create a new sticker set owned by a user.
 */
ctx.createNewStickerSet({
  user_id: 12345, // User identifier of the created sticker set owner
  name: "animals_by_bot", // Short name of the sticker set (e.g., "animals_by_bot")
  title: "Animal Stickers", // Sticker set title (e.g., "Animal Stickers")
  emojis: "🐶🐱🐰", // Emojis corresponding to the sticker (e.g., "🐶🐱🐰")
  png_sticker: "file_path.png", // Optional: PNG sticker image (up to 512 KB) (file_path or URL)
  tgs_sticker: "tgs_file.tgs", // Optional: TGS animation with the sticker (file_path)
  webm_sticker: "webm_file.webm", // Optional: WEBM video with the sticker (file_path)
  sticker_type: "regular", // Optional: Type of stickers ("regular" or "mask")
  mask_position: {
    // Optional: Position for masks on faces (e.g., { point: "forehead", x_shift: 0.5, y_shift: 0.25, scale: 0.5 })
    point: "forehead",
    x_shift: 0.5,
    y_shift: 0.25,
    scale: 0.5,
  },
});
```

[addStickerToSet](https://core.telegram.org/bots/api#addstickertoset)

```js
/**
 * Add a new sticker to a sticker set.
 */
ctx.addStickerToSet({
  user_id: 12345, // User identifier of the sticker set owner
  name: "your_sticker_set", // Sticker set name (e.g., "your_sticker_set")
  emojis: "🦄", // Emojis corresponding to the sticker (e.g., "🦄")
  png_sticker: "file_path.png", // Optional: PNG sticker image (up to 512 KB) (file_path or URL)
  tgs_sticker: "tgs_file.tgs", // Optional: TGS animation with the sticker (file_path)
  webm_sticker: "webm_file.webm", // Optional: WEBM video with the sticker (file_path)
  mask_position: {
    // Optional: Position for masks on faces (e.g., { point: "forehead", x_shift: 0.5, y_shift: 0.25, scale: 0.5 })
    point: "forehead",
    x_shift: 0.5,
    y_shift: 0.25,
    scale: 0.5,
  },
});
```

[setStickerPositionInSet](https://core.telegram.org/bots/api#setstickerpositioninset)

```js
/**
 * Move a sticker to a specific position in a sticker set.
 */
ctx.setStickerPositionInSet({ sticker: "sticker_file_id", position: 2 });
```

[deleteStickerFromSet](https://core.telegram.org/bots/api#deletestickerfromset)

```js
/**
 * Delete a sticker from a sticker set.
 */
ctx.deleteStickerFromSet({ sticker: "sticker_file_id" });
```

[setStickerSetThumbnail](https://core.telegram.org/bots/api#setstickersetthumbnail)

```js
/**
 * Set the thumbnail of a sticker set.
 */
ctx.setStickerSetThumbnail({
  name: "your_sticker_set", // Sticker set name (e.g., "your_sticker_set")
  user_id: 12345, // User identifier of the sticker set owner
  thumb: "thumbnail_file.png", // Optional: PNG image with the thumbnail (up to 128 KB) or TGS animation (up to 32 KB)
});
```

[editMessageText](https://core.telegram.org/bots/api#editmessagetext)

```js
/**
 * Edit a text or game message.
 */
ctx.editMessageText({
  chat_id: "@your_channel", // Required: Chat ID or channel username (e.g., "@your_channel")
  message_id: 12345, // Required: Identifier of the message to edit (e.g., 12345)
  text: "Updated text", // New text of the message (1-4096 characters) (e.g., "Updated text")
  parse_mode: "Markdown", // Optional: Text formatting mode (e.g., "Markdown")
  reply_markup: {
    // Optional: Custom inline keyboard (e.g., { "inline_keyboard": [["Option 1", "Option 2"]] })
    inline_keyboard: [["Option 1", "Option 2"]],
  },
  entities: [
    // Optional: Special text entities (e.g., { type: "bold", offset: 0, length: 5 })
    { type: "bold", offset: 0, length: 5 },
  ],
  disable_web_page_preview: true, // Optional: Disable link previews (e.g., true)
});
```

[editMessageCaption](https://core.telegram.org/bots/api#editmessagecaption)

```js
/**
 * Edit the caption of a message.
 */
ctx.editMessageCaption({
  chat_id: "@your_channel", // Required: Chat ID or channel username (e.g., "@your_channel")
  message_id: 12345, // Required: Identifier of the message to edit (e.g., 12345)
  caption: "Updated caption", // Optional: New caption of the message (0-1024 characters) (e.g., "Updated caption")
  parse_mode: "Markdown", // Optional: Text formatting mode (e.g., "Markdown")
  reply_markup: {
    // Optional: Custom inline keyboard (e.g., { "inline_keyboard": [["Option 1", "Option 2"]] })
    inline_keyboard: [["Option 1", "Option 2"]],
  },
  caption_entities: [
    // Optional: Special text entities for the caption (e.g., { type: "bold", offset: 0, length: 5 })
    { type: "bold", offset: 0, length: 5 },
  ],
});
```

[editMessageMedia](https://core.telegram.org/bots/api#editmessagemedia)

```js
/**
 * Edit animation, audio, document, photo, or video messages.
 */
ctx.editMessageMedia({
  media: {
    // Required: New media content for the message
    type: "photo", // Media type (e.g., "photo")
    media: "file_id_or_url", // Media file ID or URL (e.g., "file_id_or_url")
  },
  chat_id: "@your_channel", // Required: Chat ID or channel username (e.g., "@your_channel")
  message_id: 12345, // Required: Identifier of the message to edit (e.g., 12345)
  reply_markup: {
    // Optional: New inline keyboard (e.g., { "inline_keyboard": [["Option 1", "Option 2"]] })
    inline_keyboard: [["Option 1", "Option 2"]],
  },
});
```

[editMessageReplyMarkup](https://core.telegram.org/bots/api#editmessagereplymarkup)

```js
/**
 * Edit the reply markup of a message.
 */
ctx.editMessageReplyMarkup({
  chat_id: "@your_channel", // Required: Chat ID or channel username (e.g., "@your_channel")
  message_id: 12345, // Required: Identifier of the message to edit (e.g., 12345)
  reply_markup: {
    // Optional: New inline keyboard (e.g., { "inline_keyboard": [["Option 1", "Option 2"]] })
    inline_keyboard: [["Option 1", "Option 2"]],
  },
});
```

[deleteMessage](https://core.telegram.org/bots/api#deletemessage)

```js
/**
 * Delete a message.
 */
ctx.deleteMessage({
  chat_id: "@your_channel", // Optional: Chat ID or channel username (e.g., "@your_channel")
  message_id: 12345, // Optional: Identifier of the message to delete (e.g., 12345)
});
```
