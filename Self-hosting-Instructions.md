So you want to run a local instance of 007Bot?

I think we can do that.

If you don't want to read the details, [read the TL;DR!](#tldr)

# Requirements
* Internet connection
* `git` command line tools
* `NodeJS` and `npm` installed on your system.

# Cloning the repo
Run `git clone https://github.com/MikeModder/007Bot.git` in a terminal window. (If you're on macOS / OS X / most Linux distros this is simply called `Terminal`, under Windows, either `Command Prompt` or `Powershell` will work. If you're running this under WSL (Windows Subsystem for Linux) follow allong with the Linux guide.)


# Filling in the config
Open `config.json.example` in your favorite text editor. (On Windows, `Notepad++` is reccomended, while on macOS/OS X/Linux `nano` will work just fine)

In the token field, place your bot's token. Replace the ID with your ID, and fill in any API keys as you see fit. When you're done, save the file as `config.json`.

# Installing dependencies
Fisrt, `cd` into the folder where you cloned the source code. If you ran the command as given above, run `cd 007Bot`. This will put us in the correct directory. In this folder, run `npm i` to download all the dependencies for the bot to run. This make take a few minutes depending on your internet speed. If you get any errors, try loking them up on Google.

# Doing a test run
Once you have all the dependencies met, it's time to start the bot to make sure it works! While in the bot's folder, run `npm start`. If everything went well you will see `Bot is ready! Logged in as {Bot's Username}.
Serving x users, in x servers.` If there were any errors, make sure you ran `npm i` and have the latest version of the source. You can pull the latest source at any time by running `git pull` in the terminal.

# Running in the background
If you're deploying the bot to something like a server, you'll likely want it to run in the backgroud. You can achieve this with modules like `pm2` (`npm i -g pm2`) or `forever` (`npm i -g forever`).

For the sake of not writing a pm2 usage guide, you can use `pm2 start 007Bot.js` to start the bot, and `pm2 stop 007Bot.js` to stop it.

# Maintaining
The bot will get updates from time to time. If you are the owner of the bot instance, you can simply run `]update` to automatically run `git pull` and `npm i` for you. (If you set your prefix to something other than `]`, use that instead.)

# TL;DR
Make sure `git`, `node`, and `npm` commands are installed and work.

`git clone https://github.com/MikeModder/007Bot.git`

`cd 007Bot`

`npm i`

`npm start`

