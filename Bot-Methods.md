## Bot

Bot is a default `identifier` name to access the following functions in Telesun library

> you can change the `identifier` name from `Bot` to anything you like

```js
const bot = new Bot.Telesun("your-bot-token");
```

```js
//Execute at all cases
bot.Use((ctx)=>{...})

//Executes on /start command
bot.Start((ctx)=>{...})

//Executes when <hello> message sent to bot
bot.Hears('hello',(ctx)=>{...})

//Executes on /help command
bot.Help((ctx)=>{...})

//Executes on any Message
bot.Message((ctx)=>{...})

//Executes on any inline keyboard clicked
bot.Cbquery((ctx)=>{...})

//Executed when mykeyboard inline keyboard clicked
bot.Action('mykeyboard',(ctx)=>{...})

//Executes when contact sent
bot.Contact((ctx)=>{...})

//Executes on searching for inline queries
bot.Inline_query((ctx)=>{...})

//Executes on any photo sent
bot.Photo((ctx)=>{...})

//Executes on any video sent
bot.Video((ctx)=>{...})

//Executes on any voice sent
bot.Voice((ctx)=>{...})

//Executes on any document sent
bot.Document((ctx)=>{...})

//Executes on any audio sent
bot.Audio((ctx)=>{...})

//Executes on any Text sent
bot.Text((ctx)=>{...})

//Executes on any sticker sent
bot.Stiker((ctx)=>{...})

//Executes on any commands sent
bot.Commands((ctx)=>{...})

//Executes on hello command only
bot.Command('hello',(ctx)=>{...})

//Executes on username stage only
bot.Stage('username', (ctx)=>{...})

//Executes on any Edited messages
bot.Edited_message((ctx)=>{})

//Executes on any channel post
bot.Channel_post((ctx)=>{})

//Executes on any edited channel posts
bot.Edited_channel_post((ctx)=>{})

//Executes on any chosen inline result
bot.Chosen_inline_result((ctx)=>{})

//Executes on shipping query
bot.Shipping_query((ctx)=>{}))

//Executes on pre checkout query
bot.Pre_checkout_query((ctx)=>{})

//Executes on Poll sent by bots
bot.Poll((ctx)=>{})

//Executes on answered poll
bot.Poll_answer((ctx)=>{})

//Executes on when bot is blocker or unblocked on chats
bot.My_chat_member((ctx)=>{})

//Executes when a chat member's status was updated in a chat
bot.Chat_member((ctx)=>{})

//Executes when request to join the chat has been sent
bot.Chat_join_request((ctx)=>{})
```

### Use()

> - Executes without any condition
> - use this function on `upper part` of you code

### Start()

> - Executes on `/start` command only

### Hears()

> - Executes on `specific first parameter you have secified `

```js
/**
 * Executes when user type <hello> on bot
 */
bot.Hears('hello',(ctx)=>{...})

/**regex*/
bot.Hears(/hello/,(ctx)=>{...})

/**array as string*/
bot.Hears(['hello', 'hi'],(ctx)=>{...})
```

> ### Help()
>
> - Executes on `/help` command only

> ### Message()
>
> - Executes on any message like, `text`, `commands`, `files` ...

> ### Cbquery()
>
> - Executes on `any inline keyboard clicked`

> ### Action()
>
> - Executes on `specific inline keyboard clicked`

```js
/**
 * Executes only when mykeyboard clicked
*/
bot.Action('mykeyboard',(ctx)=>{...})

/**regex*/
bot.Action(/mykeyboard/,(ctx)=>{...})

/**array as string*/
bot.Action(['mykeyboard', 'secondkbd'],(ctx)=>{...})
```

> ### Contact()
>
> - Executes only when user share thier `Phone Number`

> ### Inline_query()
>
> - Executes on `inline Queries`

> ### Photo()
>
> - Executes on `any photo` sent

> ### Video()
>
> - Executes on `any Video` sent

> ### Document()
>
> - Executes on `any document` sent

> ### Audio()
>
> - Executes on `any audio` sent

> ### Voice()
>
> - Executes on `any voice` sent

> ### Text()
>
> - Executes on `any text message` sent

> ### Stiker()
>
> - Executes on `any sticker sent`

> ### Commands()
>
> - Executes on `any command sent`

> ### Command()
>
> - Executed on `specific command` you have specified

```js

/**
 * Executed when user sent /mycommand command
*/

bot.Command('mycommand',(ctx)=>{...})

/**regex*/
bot.Command(/mycommand/,(ctx)=>{...})

/**array as string*/
bot.Command(['mycommand', 'command2'],(ctx)=>{...})

```

> ### Stage()
>
> - Executes on `specific stage` specified
> - use for `registrations or consecutive` tasks

```js
/**
 * Executes if username string is saved as stage
*/
bot.Stage('username', (ctx)=>{...})
```

💪 **if you like us to add some more methods, then contact [`--ME--`](https://t.me/Me_abd)**
