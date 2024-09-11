## Installing
Let's get your bot up and running! First of all, download Housatic from the [releases tab](https://github.com/Wekendd/housatic-cli/releases/latest) in the github repository. Be sure to select the correct file for your operating system! How you run the downloaded file differs depending on your operating system.

* **Windows:** Double click the .exe file, and click `More info`, then `Run anyway`.
* **MacOS:** Open terminal, and run `chmod 755 /path/to/file`. Then try double clicking the downloaded file. If you get an unidentified developer popup, follow [these](https://support.apple.com/en-mo/guide/mac-help/mh40616/mac) steps.
* **Linux:** Open terminal, and run `chmod 755 /path/to/file`. Then run double click it or run `./path/to/file` in terminal.

Upon running the app for the first time, your housatic directory should be created! This directory will hold all of your bots. The location of this directory differs on your OS.

| Operating System | Path                                   |
|------------------|----------------------------------------|
| Windows          | %appdata%/housatic                     |
| MacOS            | ~/Library/Application Support/housatic |
| Linux            | ~/housatic                             |


## Creating a bot
Let's create your first bot! Start by opening the program, and selecting `Create a bot`. Following the instructions, input:

1. A name to label the bot
2. The owner of the house the bot will be visiting and living in
3. The slot of that target house (what number slot is the house when you use /visit)

Completing this process will create a new bot folder, located in the .../housatic/bots directory.

To get it running, from the main menu, select `Control a bot`, and select the name of the bot you just created. Then, select `Start`. Since this is your first time starting it, you'll need to provide a Minecraft account to run on. Once you've logged in with the provided link, your bot should be up and running on Hypixel! Take a minute to explore and familiarize yourself with the bot control panel a little more.

## Scripting
In Housatic, the way we get bots to actually _do stuff_ is by scripting in Javascript. I recommend you familiarize yourself a little bit with JS basics before getting started with scripting.

When a bot starts up, Housatic runs the `index.js` file in a given bot's folder. So, let's start there. Open this file in the text editor of your choice (though we and just about everyone else recommend VSCode). First off, [let's learn how to listen to events. ➜](https://github.com/Wekendd/housatic-cli/wiki/Events)