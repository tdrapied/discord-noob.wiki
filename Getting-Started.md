# Installing the necessary programs
1. The first thing you will need is [Node.js](https://nodejs.org/en/), which can be seen as the programming language used by this tool and the one that you need to use to bring your bot to life.

   To test that you have it installed open your terminal (look for `cmd` on Windows) and type `npm -v`, if Node.js is correctly installed it'll tell you the version it's under, otherwise you'll get an error.

2. Create a folder where you'll have all your bot stuff and remember its path (something like `C:\Users\Pierre\Desktop\MyBot` on Windows or `/home/pierre/MyBot` on Linux)

3. Place the installation files that you can find [here](releases page?) (not available right now), it contains two main files, `index.js` that we will edit soon enough and `start.sh` or `start.bat` depending on your OS, open the start file to install everything automatically.

**OR**

3. Open your terminal, move to the folder your bot will be at (using the command `cd <path>`) and execute the following commands:
```
npm init -y
npm i discord-noob
```

4. Open the `index.js` file or create a new one with that name with your prefered text editor it should contain something like this:
```
(async function() {
    const Noob = require('discord-noob');

    const noob = new Noob.Client({
        //REPLACE THIS WITH YOUR MAIN CONFIG
    });

    // ADD HERE THE COMMAND AND ACTION CONFIGS

    noob.start();

})();
```
# Configuring your bot
Before anything you need to get a bot account from discord, here's a [guide](https://www.writebots.com/discord-bot-token/) about how to do so step by step, once done you should have a `token` which can be seen as a key to control that account, keep it secret and don't share it or other people could do bad stuff with your bot !!
There it will also show you how to get a link for people to include your bot in their servers.
## Main config
The main config needs to be placed where the big `//REPLACE THIS WITH YOUR MAIN CONFIG` in `index.js` is located, a full list of the things that can be configured can be found [here](https://github.com/AH-REM/discord-noob/wiki/Client#Configuration) but here are the "main" ones:
```
    const noob = new Noob.Client({
        token: 'Replace this with your bot token',
        prefix: '!'
    });
```
One is your bot's token and the other is the prefix it'll have for its commands, easy. *don't erase the '' around them !*

Your bot should be working now, you can start it by using the `start.sh` or `start.bat` files or by opening your terminal and running the command `node .`, it'll connect to the bot account you created but it won't do much, since you haven't configured any command or action.
## Setting up commands and actions
Commands and actions are configured in .yml files, you can find how that format works [here](https://github.com/AH-REM/discord-noob/wiki/YAML), don't be afraid it's really intuitive.

To can find how Commands work go [here](https://github.com/AH-REM/discord-noob/wiki/Commands), and for Actions go [here](https://github.com/AH-REM/discord-noob/wiki/Actions), if you see any word that you don't understand and it's in blue click on it, it'll take you another page telling what it is. 