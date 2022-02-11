# The "Kahlifar Bot"

## Description
This bot is used to generally interact with the community.
It also gives the users some information to just everything (_See the commands_)

## Commands

### Commands table of contents
- [General Commands](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#general-commands)
  - [help](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#help)
  - [ping](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#ping)
  - [discord](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#discord)
  - [ip](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#ip)
  - [bewerbung](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#bewerbung)
- [Admin / Mod Commands](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#admin--mod-commands)
  - [send](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#send)
  - [status](https://github.com/Fynnyx/KahlifarBots/wiki/Kahlifar-Bot#status)

### General Commands
These commands can be used by everyone on the server.

#### Help
`/help`

This displays all commands the bot has with a short description.

---

#### Ping
`/ping`

Shows you the current ping of the bot.

---

#### Discord
`/discord`

Send you the invite link to the discord server.

---

#### IP
`/ip`

The bots sends you the IP of the minecraft server.

--- 

#### Bewerbung
`/bewerbung <age> <mcname> <discovery>`

Send an application to the server.
Your mcname will be automatically verified and on confirmation it will be added to the Server.
The age and discovery is just information to us so we can know how old our community is and the discovery is to know from where or who the users joined.

---
---


### Admin / Mod Commands
These commands can only be used by admins and mods.


#### Send
`/send [TEXT, EMBED, SELECT, EXTRA] <filename>`

Permissions: `MANAGE_MESSAGES`

Staff Members can send Simple Texts, Embeds, Dropdowns and some Extra things. These need to be predefined in the assets folder.

---

#### Status
`/status [START, STOP, SET, NEWS] {value}`

Permissions: `MANAGE_NICKNAMES`

With this command the status of the Bot can be changed.
Generaly it has a loop through a few messages.


With the STOP parameter you can stop this loop and set it to a default value.

The START parameter will start the loop again.

The SET parameter will set the status to the value you give.

The NEWS will change the news message in the loop to your set value

---
---


## Features