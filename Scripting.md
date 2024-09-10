# Events
## What are events?
Events are used to react to events in-game. For example, if you need the bot to do something upon receiving a certain chat message, you can achieve that with events.

## Registering events
To register an event to Housatic, use the `register()` method. The event identifier goes in the first argument, then a function containing code you want to run when the event is triggered goes in the second argument.

```js
// Referencing a predefined chat() function
register("chat", chat());

function chat() {
    // code to run
}
```
```js
// Using an anonymous arrow function
register("houseJoin", () => {
    // runs upon joining any house
});
```

## List of supported Events

### Housatic Events

| Event      | Description                                   |
|------------|-----------------------------------------------|
| houseSpawn | triggers when the bot joins any house         |
| chat       | triggers when the bot receives a chat message |
|            |                                               |

### Mineflayer Events
All mineflayer events are supported in addition to Housatic events. You can view a full list of them [here](https://github.com/PrismarineJS/mineflayer/blob/master/docs/api.md#events).

# Housatic Object
## What is the housatic object?
The housatic object contains specialized functions provided by Housatic that are either relatively useful for easy bot management or directly related to Housatic itself.

## Housatic Functions
Housatic functions can be accessed by using the global `housatic` object.
```js
housatic.chat("Hello World!"); // Send a chat message as the bot
housatic.log("This is only in the logs!"); // Add messages to the console
```

| Function   | Parameters | Description                                   |
|------------|------------|-----------------------------------------------|
| chat       | message | Adds `message` to a specialized chat queue to help prevent chat spam. Returns a promise that's resolved when the message is sent.|
| log        | message | Adds `message` to Housatic's bot logs. |
| wait       | length (ms) | Returns a promise that's resolved `length` milliseconds later |