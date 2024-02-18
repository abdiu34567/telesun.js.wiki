> refer [Message Entities](https://core.telegram.org/bots/api#messageentity) for more


```js
bot.use((ctx)=>{
  let entities = [
    {
      type: "bot_command",
      offset: 0,
      length: 10,
    },
    {
      type: "mention",
      offset: 0,
      length: 10,
    },
  ];

  ctx.reply("Javascript is Love",{
    parse_mode: "HTML",
    entities: entities,
  });
})
```
