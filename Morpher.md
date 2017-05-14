Morpher is actually quite simple, when you think about it. It monitors all messages on one server's channel and sends them using an embed over to another server's channel.

As of [f74ee60](https://github.com/RiiConnect24/RC24-Bot/blob/f74ee601fd2089cae865fe74ef456e21ef6ee0f4/modules/morpher.rb#L15-L23), the following can be found from lines 15 and 23:

```ruby
@original_channel = if Config.debug
                     # Testing server #announcements
                     event.bot.channel(278741282568798209, event.bot.server(254417537746337792))
                   else
                     # RiiConnect24 #announcements
                     event.bot.channel(206934926136705024, event.bot.server(206934458954153984))
                   end
        # ID of mirror server
        @mirrored_channel = event.bot.channel(278674706377211915, event.bot.server(278674706377211915))
```

The reason it has `Config.debug` was so that we could easily switch between running locally and on "production".

Inside, Morpher sets up an event listener for every message and checks the channel. If the channel equals the original channel, an embed is created, like so:

![Morpher announcement example](https://github.com/RiiConnect24/RC24-Bot/wiki/morpher-example.png)

The format for the embed is to have the user sending the method as the author of said embed. Since at RC24 we use Morpher to show announcements, the title is New announcement! and the body is the text. Just in case it takes a while to send, we also include a timestamp of when the original announcement was sent. After this embed is sent, we store in morpher.yml the id of the original message and the embed sent.

Upon editing, we update the embed sent with the new text and the edited timestamp. We then edit the mirrored message with the embedded message.

Upon deletion, we just delete the embed.

Of course, if there's a message sent that wasn't logged in morpher.yml, we send an error. Due to this, all messages must be synced before hand. Ignore all 400 errors. Here's what to do:

```
eval Morpher.setup_channels(event)
eval Morpher.sync_announcements
```