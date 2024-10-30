## `next` Middleware in Telesun

The `next` middleware in Telesun helps you control the order and flow of middleware (handlers) in your bot. This means each function can decide if it should allow the next function in the chain to execute, or stop there. This is useful for creating organized and layered bot logic.

### Example Usage of `next`

1. **Initialize Your Bot**  
   Start by setting up Telesun with your bot token:

   ```javascript
   const telesun = new Telesun({
     telegram: "7172550832:AAEmrWIvLICZn-pAiIdNXbIr1s1P-GsLAVw",
   });
   ```

2. **Chain Middleware with `next()`**  
   Use `next()` to control when each handler is executed:

   ```javascript
   // First middleware handles text messages, then calls `next()`
   telesun.text((ctx, next) => {
     ctx.reply("Text message received.");
     next(); // Passes control to the next middleware
   });

   // Second middleware reacts to any message, after `next()` is called above
   telesun.on("message", (ctx) => {
     ctx.reply("This is a general message handler.");
   });

   // A middleware without `next()` stops the flow
   telesun.use((ctx) => {
     ctx.reply("This middleware stops here.");
     // No `next()` call, so nothing after this will run
   });
   ```

### How It Works

- **`next()` in a Middleware**: Calling `next()` in a function passes control to the next handler in line. If `next()` isn’t called, the chain stops there.
- **Order of Execution**: Handlers run in the order they’re added. If a middleware doesn’t call `next()`, anything registered after it won’t run.

### Key Points to Remember

- **Flexible Control**: Use `next()` to choose which parts of your code should run after each middleware.
- **Organized Flow**: Control your bot’s flow by ordering functions and conditionally stopping or continuing with `next()`.
- **Conditional Execution**: If a condition isn’t met, omit `next()` to stop the chain—useful for access control or specific conditions.

With `next()`, you can create well-structured and flexible bot logic, making each middleware responsible for a specific part of the interaction. This keeps your bot code clean and maintainable.
