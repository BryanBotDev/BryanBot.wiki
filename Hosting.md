# Self-hosting BrayanBot

There are currently two ways to self-host BrayanBot.

- [Self-hosting BrayanBot](#self-hosting-brayanbot)
  - [🖥️ Hosting Manually (Recommended)](#️-hosting-manually-recommended)
    - [🚧 Prerequisites](#-prerequisites)
    - [💻 Installation](#-installation)
  - [🐋 Docker Installation (Advanced)](#-docker-installation-advanced)
    - [🚧 Prerequisites](#-prerequisites-1)
    - [🖥️ Installation](#️-installation)
      - [Building Locally](#building-locally)
      - [Using the Public Image](#using-the-public-image)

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

1. `docker pull notashelf/brayanbot`
2. `docker run -t brayanbot`

And this will run your instance of BrayanBot!

> **In the future, you will be able to use docker-compose to take scalability to another level!**


