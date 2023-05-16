> refer [menu button](https://core.telegram.org/bots/api#menubutton) for more

```js
//how to use menu button
bot.Use((ctx)=>{
  let menu_button = {
    type: "commands",
  };
  ctx.setChatMenuButton({ chat_id: ctx.chat, menu_button: menu_button });
}
```
