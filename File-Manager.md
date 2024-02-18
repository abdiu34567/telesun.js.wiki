This class offers methods to interact with files and media on the Telegram platform. Let's explore the class and its methods in detail, providing more usage examples for clarity.

#### Methods Overview

- `getUserProfilePhotos(objParam)`: Retrieves a list of profile pictures for a user.
- `getFile(objParam)`: Gets information about a file and prepares it for downloading.

#### Usage Examples

##### getUserProfilePhotos

**Objective:** To fetch a user's profile photos.

**Options:**
- `user_id`: Unique identifier of the target user.
- `offset`: Sequential number of the first photo to be returned (optional).
- `limit`: Limits the number of photos to be retrieved (optional).

**Example Usage:**

```javascript
bot.on("message", (ctx) => {
  const userId = ctx.message.from.id;
  const options = {
    user_id: userId,
    offset: 0, // Optional
    limit: 5 // Optional
  };
  ctx.getUserProfilePhotos(options);
});
```

##### getFile

**Objective:** To get detailed information about a file.

**Options:**
- `file_id`: File identifier to get info about.

**Example Usage:**

```javascript
bot.on("document", (ctx) => {
  const fileId = ctx.message.document.file_id;
  const options = {
    file_id: fileId
  };
  ctx.getFile(options);
});
```