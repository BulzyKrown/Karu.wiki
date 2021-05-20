It may happen at some point that karu is unable to execute any of the commands in the correct way. Although we have tried to patch up all the errors of this type, we are not exempt from having missed a few mistakes, so here we will show you how to solve them.

## General problems
### Karu does not send the message as an embed
When the bot cannot send the default messages, which in most commands is in embed. The bot may adapt the content according to the permissions it has within the channel or the server.


> Original
```diff
+EMBED_LINKS
```
![Exmaple](https://cdn.discordapp.com/attachments/790738734865842187/797436982329606164/unknown.png)

> Adapted
```diff
-EMBED_LINKS
```
![Example](https://cdn.discordapp.com/attachments/790738752142180352/797432770514386955/unknown.png)

### How to fix <img align="left" src="https://cdn.discordapp.com/emojis/568377005805142017.png" width="20">
By default, karu brings the necessary permissions to operate smoothly on the server. In case you do not have these permissions, you can add them in a role or within the channel where the bot will be used.

```diff
+ SEND_MESSAGES
+ EMBED_LINKS
+ ATTACH_FILES
+ USE_EXTERNAL_EMOJIS
```

### Frequently Asked Questions
`Q:` **How do I get the bot on my server?**  
`A:` You can invite her from the following link: [Click me!](https://discord.com/oauth2/authorize?client_id=413909677252935680&permissions=321632&redirect_uri=https%3A%2F%2Fdiscord.gg%2FSYYBU2F&response_type=code&scope=bot)

`Q:` **How do I get the bot to work?**  
`A:` Once in your server, you can use the default bot prefix of `k-` to use commands. In order to see all of Karu's available commands use the command `//help`.

`Q:` **How do I use NSFW commands in my server?**  
`A:` To use Karu's NSFW commands, you must first set specific text channels to nsfw.
To do this you must have administrator privileges on your server. Go to the text channel you want to use for NSFW commands, click on the `Edit Channel` button, and in the overview page check the "_Set as NSFW channel_" setting.
