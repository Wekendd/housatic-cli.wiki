# Getting started
Scripting is the 


***


# Housatic object
The housatic object contains specialized methods provided by Housatic that are either useful for easy bot management or directly related to Housatic itself. Housatic provides a few built-in, which can be accessed by using the global `housatic` object.
```js
housatic.chat("Hello World!"); // Send a chat message as the bot
housatic.log("This is only in the logs!"); // Add messages to the console
```

| Function   | Parameters | Description                                   |
|------------|------------|-----------------------------------------------|
| chat       | message | Adds `message` to a specialized chat queue to help prevent chat spam. Returns a promise that's resolved when the message is sent.|
| log        | message | Adds `message` to Housatic's bot logs. |
| wait       | length (ms) | Returns a promise that's resolved `length` milliseconds later |

# Mineflayer object
The global `mineflayer` object contains all methods and properties provided by Mineflayer. You can use this to read the bot's surroundings, perform actions as the bot, and loads more. All methods, properties, and functions are listed [here](https://github.com/PrismarineJS/mineflayer/blob/master/docs/api.md#bot).

***

# Using node modules
With Housatic, you're able to install and use node modules with your bots to unlock the full power of the Javascript ecosystem! It's pretty simple to get set up with a node module too, just follow these steps:
1. Open a bot folder in terminal
2. Run `npm install <package>`
3. Access the node module in your script with `require("<package>")`