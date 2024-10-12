## Housatic Object

### Pause, then log
You can await `housatic.wait` within an async function to pause execution for however many milliseconds.
```js
await housatic.wait(1000); // Wait 1000 ms
housatic.log("This is only in the logs!"); // Log message to the console
```

### leakChat() in action
This example slowly leaks out 20 messages, with a constant 1s interval between each.
```js
for (i = 0; i < 20; i++) {
    await housatic.leakChat("test");
}
housatic.log("Done!"); // Run after all messages are sent
```

### burstChat() in action
This sends 9 messages instantly, then sends the rest with 1s between each, as tokens recharge.
```js
for (i = 0; i < 20; i++) {
    await housatic.burstChat("test");
}
housatic.log("Done!"); // Run after all messages are sent
```

### More on burstChat()
This will send 5 messages instantly, wait 5 seconds (allowing 5 tokens to recharge), then send 9 messages instantly. The rest remaining messages from the second loop will be spaced out by a 1s interval, as tokens are recharged and used.
```js
for (i = 0; i < 5; i++) {
    await housatic.burstChat("test");
}

await housatic.wait(5000);

for (i = 0; i < 15; i++) {
    await housatic.burstChat("test");
}
```