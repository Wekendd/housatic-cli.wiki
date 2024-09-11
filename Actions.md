You might be wondering how to actually make the bot do stuff in-game at this point. Well, this is it! With these two objects, you're able to read the environment around your bot and perform actions to automate tasks.

## Housatic object
The housatic object contains specialized methods provided by Housatic that are either useful for easy bot management or directly related to Housatic itself. Housatic provides a few built-in, which can be accessed by using the global `housatic` object.
```js
housatic.chat("Hello World!"); // Send a chat message as the bot
housatic.log("This is only in the logs!"); // Log messages to the console
```

| Method     | Parameters | Description                                   |
|------------|------------|-----------------------------------------------|
| chat       | message | Adds `message` to a specialized chat queue to help prevent chat spam. Returns a promise that's resolved when the message is sent.|
| log        | message | Adds `message` to Housatic's bot logs. |
| wait       | length (ms) | Returns a promise that's resolved `length` milliseconds later |

## Mineflayer object
The global `mineflayer` object contains all methods and properties provided by Mineflayer. You can use this to read the bot's surroundings, perform actions as the bot, and loads more. All methods, properties, and functions are listed [here](https://github.com/PrismarineJS/mineflayer/blob/master/docs/api.md#bot).

***

Fantastic. This is, for the most part, all you need to create a great bot. If you need more advanced functionality though, [continue reading! ➜](https://github.com/Wekendd/housatic-cli/wiki/Advanced)