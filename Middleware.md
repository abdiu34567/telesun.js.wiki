## Middleware

Telesun now provides middleware `next()` to execute functions `non stop`

### How To use ?

```js
const bot = new Bot.Telesun("your-bot-token");
```

```js
//calls next middleware
bot.Text((ctx,next)=>{next()})

//will executed after Bot.Text(), but the execution stops here, because no next middleware is used
bot.Message((ctx)=>{...})

//never executed,
bot.Use((ctx)=>{...})
```
