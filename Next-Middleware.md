The `next` middleware in Telesun is a powerful feature designed to control the flow of middleware execution within your bot application. It allows for precise management of how registered handlers are executed, their order, and the permissions required for each to run. By utilizing `next()`, developers can create a chain of middleware, where each middleware has the option to pass control to the next one in the sequence.

This mechanism enables the construction of complex logic flows and ensures that middleware can be modular and reusable, with each performing its dedicated task before optionally handing over to the next piece of middleware.

### How to Use `next` Middleware

To utilize the `next` middleware functionality in Telesun, follow these steps:

1. **Initialize your bot** with Telesun by connecting it to your bot token:

```javascript
const telesun = new Telesun.config({
      telegram: '7172550832:AAEmrWIvLICZn-pAiIdNXbIr1s1P-GsLAVw',
    });
```

2. **Chain middleware** using the `next` function to control the flow of execution:

```javascript
// Calls the next middleware in the chain
telesun.text((ctx, next) => {
  // Perform some actions
  next(); // Pass control to the next middleware
});

// This middleware will be executed after bot.text(), provided the next() was called
telesun.on('message', (ctx) => {
  // This function will execute and its actions performed
});

// This middleware is never executed because the previous middleware does not call next()
telesun.use((ctx) => {
  // Actions here are not reached
});
```

In the example above:
- The first middleware function handles text messages and then calls `next()` to pass control.
- The second middleware reacts to any message, performing its logic since it follows a call to `next()`.
- The third middleware is not executed because the middleware before it does not pass control forward with `next()`.

### Important Considerations

- The `next` function allows for flexible and dynamic control over the execution of middleware, enabling a "non-stop" execution flow if desired.
- Middleware are executed in the order they are registered unless the flow is explicitly altered with `next()`.
- Omitting a call to `next()` in a middleware will stop the chain of execution, making it a powerful tool for conditional middleware execution and access control.

By understanding and utilizing the `next` middleware, you can create more structured, maintainable, and efficient Telegram bots using Telesun.