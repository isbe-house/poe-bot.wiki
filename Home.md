Welcome to the poe-bot wiki!

# Discord Commands

All commands on the discord bot are prefixed with `/poe`. 

## /poe register

This is the primary registration command. You will need to run it before running any other `/poe ...` commands. 

## /poe profile

This command will confirm if you have current API access, and print out your profile to the chat. 

## /poe price_stash

| Argument | Required | Description |
| -------- | -------- | ----------- |
| league | Yes | The league of the stash you wish to parse. |
| name | Yes | The name of the stash you wish to prase. |
| full_stats | Optional | Print extra stats about your stash. |
| public | Optional | Print the bot's reply into the current channel for everyone to see. By default the message is Ephemeral (Only you can see it, and it goes away after some time). |

There are some limitations to be aware of with this command. 

- It generally doesn't know how to handle anything more complex than currency and some basic trade Items. Armor, Weapons, and Trinkets are 0 value. 
- It takes 5 minutes before I can access the stash tab after you last edited it. This means you need to edit the stash, then not touch it for 5 minutes, then run this command. If you run it sooner than that you will get old data. 

## /poe character

**WIP**, currently really doesn't do anything.

## /poe test

This does nothing, please ignore.