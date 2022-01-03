# Self-hosting BrayanBot

There are currently two ways to self-host BrayanBot.

- [Self-hosting BrayanBot](#self-hosting-brayanbot)
  - [🛠️ Pre-Installation Steps](#️-pre-installation-steps)
    - [Setting up a bot application](#setting-up-a-bot-application)
      - [Creating your bot Account](#creating-your-bot-account)
      - [Adding the Bot to your Server](#adding-the-bot-to-your-server)
  - [🖥️ Hosting Manually (Recommended)](#️-hosting-manually-recommended)
    - [🚧 Prerequisites](#-prerequisites)
    - [💻 Installation](#-installation)
  - [🐋 Docker Installation (Advanced)](#-docker-installation-advanced)
    - [🚧 Prerequisites](#-prerequisites-1)
    - [🖥️ Installation](#️-installation)
      - [Building Locally](#building-locally)
      - [Using the Public Image](#using-the-public-image)
  - [⚙️ Customizing](#️-customizing)

## 🛠️ Pre-Installation Steps
### Setting up a bot application
#### Creating your bot Account
1) Open the [Discord Developer Portal](https://discord.com/developers/applications/me).
3) Click on the **New Application** button.
4) Enter a name for your application.
5) Click the **Create** button. _You can edit your application's **name**, **description** and **avatar** on the same page._
6) Save the changes if you have made any.
7) Move to the **Bot** tab on the left panel.
8) Click on **Add Bot** button on right side then click confirm the window by clicking **Yes, do it!** _In this page, you can change your bot's avatar & username._

#### Adding the Bot to your Server
- To create an invite link, head back to the [My Apps](https://discord.com/developers/applications/me) page under the **Applications** section, click on your bot application, and open the **OAuth2** page from the left panel.

1. At the bottom of the page, you'll find Discord's OAuth2 URL generator. Select the **bot** and **applications.commands** selections. Once you select the bot option, a list of permissions will appear, then select **Administrator**(Recommended).

2. Grab the link via the **Copy** button and enter it in your browser's URL.

3. Choose the server you want to add it to and click "Authorize". Do note that you'll need the "Manage Server" permission on a server to add your bot there. This should then present you a nice confirmation message:

## 🖥️ Hosting Manually (Recommended)

Hosting the bot on a local machine or a remote server is the recommended way to host the bot. You may choose to use a [Discord Bot Host]() but it will be a lot easier to debug and edit your bot on a local/remote server that you have direct access to.

### 🚧 Prerequisites

If you are hosting manually, you will need the following prerequisites:

- [Git](https://git-scm.com/downloads)
- [NodeJS](https://nodejs.org/en/)
- NPM or [Yarn](https://yarnpkg.com/)

### 💻 Installation
Now that we have installed the prerequisites, let's clone the source code and move into the bot's directory.


1. `git clone https://github.com/DakshNamdev/BrayanBot.git`
2. `cd BrayanBot`

Now copy `example.config.yml` to `config.yml`, install dependencies and run the bot. You will need to enter your bot token in `config.yml` for the bot to start.

3. `cp example.config.yml config.yml`(Linux) or `copy example.config.yml config.yml` (Windows)
4. `npm install` or `yarn`
5. `npm run start` or `yarn start`

And that's it, you have successfully started your bot! Now you may proceed to create amazing addons for your bot :)

> 💡 Ran into a problem? Join our [support server](https://discord.gg/EgeZxGg6ev)

## 🐋 Docker Installation (Advanced)

Installing on Docker allows you to easily deploy BrayanBot on any machine with ease. If you are planning to scale your server to your needs or to run multiple instances of BrayanBot; Docker is the recommended way.

### 🚧 Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker-Compose (WIP)](https://docs.docker.com/compose/install/)

### 🖥️ Installation 

#### Building Locally 

If you have made any changes to the bot's source code, you will need to build the Docker image locally.

1. `docker build -t brayanbot ./`
2. `docker run -t brayanbot`

Simple as that!

#### Using the Public Image

If you wish only to run an instance of the bot without any changes, you may use the official Docker Image

1. `docker pull brayanbot/brayanbot:latest`
2. `docker run -t brayanbot`

And this will run your instance of BrayanBot!

> **In the future, you will be able to use docker-compose to take scalability to another level!**

## ⚙️ Customizing

To see the instructions on customizing BrayanBot, please see the [Customizing](Customizing) Page of the Wiki.


