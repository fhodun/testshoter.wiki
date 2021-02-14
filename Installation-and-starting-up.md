## Prerequisites

Make sure you have installed all of the following prerequisites:

- [Node.js](https://nodejs.org/en/download/).

## Downloading Testshoter

There are several ways you can get the Testshoter:

### Cloning the GitHub repository

The recommended way to get Testshoter is to use git to directly clone repository:

```sh
git clone https://github.com/fhodun/testshoter
```

This will clone the latest version of the Testshoter repository to a **testshoter** folder.

### Downloading repository from zip file

Another way to get the Testshoter is to [download a zip copy](https://github.com/fhodun/testshoter/archive/main.zip) from the main branch on GitHub

## Creating and adding Discord bot token

Create a new Discord [application](https://discord.com/developers/applications) and in menu select bot in this click button [add bot](https://i.imgur.com/WKQgdyH.png).  
Copy [Token](https://i.imgur.com/r322GcU.png) and open `.env.example` file and paste the token to `<your-token-here>` next rename this file to `.env`.

## Inviting Bot

To add bot to server go [to](https://discord.com/developers/applications) and select your application.  
In menu select [OAuth2](https://i.imgur.com/TtXF7U2.png) and select [bot](https://i.imgur.com/TtXF7U2.png) and in te table below select `Send Messages, Menage Messages, Embed links, Attach Files`,  
then go to generated website link

## Installing required packages

Install required packages using npm in terminal:

```sh
npm install
```

## Running the bot

Run your bot using npm in terminal:

```sh
npm start
```
