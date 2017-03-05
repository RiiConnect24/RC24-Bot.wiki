RC24-Bot is based off Serie-Bot, somewhere around commit [ed69229](https://github.com/Seriell/Serie-Bot/tree/ed692290b724baa576d4a739758b962aa98c3586). From there on it branched off to be more of its own, with some commands being run.

Due to this, RC24-Bot has the same method of being set up, with `config.rb` except for some RC24 specific options. As of right now, many things are hardcoded, but for the config options I'll explain. The following `config.rb.example` is based off RC24-Bot's [f74ee60](https://github.com/Seriell/RC24-Bot/blob/f74ee601fd2089cae865fe74ef456e21ef6ee0f4/config.rb.example):
```ruby
module SerieBot
  module Config

    #~ Basic Config (Required)

    #Your bot account token. Create a bot account if you don't a bot account, get one and its token here -> https://discordapp.com/developers/applications/me/
    @token = 'your token here!'
    # The bot's App ID, which can be found at https://discordapp.com/developers/applications/me/
    @appid = 000000000000000000
    # All commands will use this symbol(s) before the command name. eg. &say has a prefix of &
    @prefix = "!"
    # Will appear after "Playing" under the bots name. Set to nil to not show a game
    @playing = "type #{prefix}help"
    @invite_url = nil  # Custom invite URL. Set to nil to use the default.

    # These users will have full access to the bot's admin commands, and by extension, the server it is hosted on.
    # Give this power with care!!
    @bot_owners = [239809536012058625, 228574821590499329] #An array of user IDS.

    # Status of the bot
    @status = "online"

    # This can't contain spaces
    @dump_dir = 'logs'

    # Set this false to use some production APIs.
    @debug = true

    # Set this to true to enable Morpher running.
    @morpher_enabled = true

    # Block specific channel IDs from being logged.
    @ignore_ids = [271724634368507904]
  end
end
```

I feel like these comments are explained fairly thoroughly, but I'll go through each anyway.

* `token`: This is your bot's account token. Grab one from https://discordapp.com/developers/applications/me/. You'll need to create a Bot User.
* `appid` is your bot's App ID. This is also called your Client ID.
* `prefix` is what your bot will use to respond to commands. For example, the default is `!` so you'd run commands like `!command`.
* `playing`: Also known as the game, this is what your bot will be playing as its status.
* `invite_url`: If you have a custom website you'd rather your bot to say whenever a user runs `invite`, put this here. Otherwise, leave it nil and it'll output your bot's Discord oauth page.
* `bot_owners`: This is the most important config option, as owners have complete control over the bot, and access to `eval`, `bash`, and `shutdown`. _**GRANT THIS WISELY!**_

There are only 3 options here that Serie-Bot doesn't have right now: `debug`, `morhper_enabled`, and `ignore_ids`.
* `debug`: This is more specifically for the `error` command, and uses a method of accessing the API that allows Wiimmfi to log error requests.
* `morphered_enabled`: This command enables Morpher, which transfers all messages from a channel to another channel on another server. Currently all things are hardcoded, so you'll need to manually edit `morpher.rb` for other usage.
* `ignore_ids`: ignores specific channel IDs from being loggged to the console.