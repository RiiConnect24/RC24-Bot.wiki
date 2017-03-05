Morpher is actually quite simple, when you think about it. It monitors all messages on one server's channel and sends them using an embed over to another server's channel.

As of [f74ee60](https://github.com/Seriell/RC24-Bot/blob/f74ee601fd2089cae865fe74ef456e21ef6ee0f4/modules/morpher.rb#L15-L23), the following can be found from lines 15 and 23:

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
