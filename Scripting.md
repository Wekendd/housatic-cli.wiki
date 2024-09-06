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