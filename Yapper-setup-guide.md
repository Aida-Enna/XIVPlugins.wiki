The way Yapper works is deceptively simple. It sends text from a chat channel you specify (like FC, Linkshell 1, CWLS 3, NN) to a discord channel. Then, if you want to reply back, you just send your message in the same discord channel. It sends it back ingame just as if you had typed it in game!

Setup is a  one-time process, and afterwards it's easy to add/remove channels.

# One-Time Setup

## Discord server/channels
1) I _highly recommend_ you make a seperate discord server for this - Anyone in the server will be able to read the chats you enable, and although only you will be able to send messages back, it's just a lot simpler and safer this way.
2) Create a seperate channel for each chat channel to wish to relay. For example, if I want to chat in FC chat and CWL1 (Cross World Link Shell 1), I might make these channel:
<img width="128" height="61" alt="image" src="https://github.com/user-attachments/assets/9d47f40e-1ce1-4590-b4aa-7990fd7499b1" />

3) Enable ``Developer Mode`` in discord. ``User Settings -> Advanced -> Developer Mode`` (this works on both mobile and desktop).

## Setting up your Discord Bot
1) [Login with your discord account here](https://discord.com/developers/applications), then click ``New Application`` on the top right.
2) Enter a name (YapperBot?), agree to the terms, and hit ``Create``.
3) Once it's complete, click on ``Bot`` on the left, then click ``Reset Token``.
<img width="889" height="438" alt="image" src="https://github.com/user-attachments/assets/95dab190-6e78-4186-bb97-a3c875615161" />

4) Click the ``Copy`` button and save that token somewhere. **DO NOT GIVE ANYONE ELSE THAT TOKEN.**
5) Scroll down a bit and turn on ``Message Content Intent`` so that your bot can read messages.
<img width="1432" height="101" alt="image" src="https://github.com/user-attachments/assets/dda1087c-e44c-404e-b6ac-4b0606791bad" />

5) Click ``Installation`` on the left, then click the copy button under ``Install Link``. Paste the link into your browser and add the bot to the server you made above. _Do not add it to a user._
<img width="1456" height="219" alt="image" src="https://github.com/user-attachments/assets/db0c2803-681e-47ee-8c35-999d82d5e262" />

## Final Steps

Your bot should now have joined your server. Open the yapper config with ``/yapper`` and paste that token from step 4 into ``Enter your bot token`` box. Then go back to Discord, right click/long press on yourself, and hit ``Copy User ID``. Paste that into the ``Enter your Discord ID`` box and hit save.

Congratulations, you've completed the one-time setup of Yapper! \o/

# Adding channels
1) Right click/long press on the channel you want to use and select ``Copy Channel ID``. Open the Yapper config window with ``/yapper`` and paste the channel ID in the ``Channel ID`` box. Select a channel type and hit ``Add``. You should see it appear in the table above.
<img width="482" height="54" alt="image" src="https://github.com/user-attachments/assets/28296e02-1084-4155-8412-eb2e44eb9c33" />

2) Messages from that chat channel should start appearing in your discord. To send text back to the game, simply respond in the discord channel.

You can add as many channels as you like, although you won't be able to respond in any of them that don't allow that sort of thing (like the NPC Dialogue channel). You can delete channels by using the ``Delete`` button in the configuration page.
