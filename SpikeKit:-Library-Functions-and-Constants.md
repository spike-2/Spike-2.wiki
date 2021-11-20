SpikeKit provides several functions and constants to provide your SpikeKit Plugin with the necessary capabilities of a bot. These are all accessed by the `spikeKit` import present in both blueprint plugins.

+ `SECOND`, `MINUTE`, and `HOUR` - {`number`} millisecond constants representing these units of time.
+ _Upcoming: `COLORS` - {"enum" Object of `number`s} Valid colors to be used with embeds (in hex color codes). See the codebase for options. Default is `PURPLE`._
+ `function send(content, channel, bot)` - Send a message to a channel of your choice.
  + `content` - {`Discord.MessageEmbed`} A MessageEmbed generated with `createEmbed()`.
  + `channel` - {`string`} The name of the channel you wish to send to *without the leading #*. See `consts.json`.
  + `bot` - {`Discord.Client`} The instantiated Discord Client passed to you through a blueprint function.
  + Throws
    + "Invalid bot" if the bot is not properly provided.
    + "Embed not provided" if the `content` is not a proper `Discord.MessageEmbed`
    + "Channel not found" if the channel you're trying to send to doesn't exist.
+ `function reply(content, message)` - Reply to an inbound message.
  + `content` - {`Discord.MessageEmbed`} A MessageEmbed generated with `createEmbed()`.
  + `channel` - {`string`} The name of the channel you wish to send to *without the leading #*.
    + **NOTE:** Not all channels are available to send to. See [`consts.json`](https://github.com/jwMaxwell/Spike-2/blob/main/consts.json) for a full list.
  + `message` - {`Discord.Message`} The inbound Discord Message passed to you through a blueprint function.
  + Throws
    + "Invalid message" if the message is not properly provided.
    + "Embed not provided" if the `content` is not a proper `Discord.MessageEmbed`
+ `function createEmbed(title, content, monotype=false, footer=null, footerImageURL=null)` - Create a `Discord.MessageEmbed` to send on.
  + Returns a `Discord.MessageEmbed`.
  + `title` - {`string`} Title of the embed.
  + `content` - {`string`} Content of the embed.
  + `monotype` - {`boolean`} True if the content should be escaped with \`\`\`yaml
  + `footer` - {`string`} Footer text
  + `footerImageURL` - {`string`} A fully qualified URL to an image to display as the footer avatar image.
  + _Upcoming: `color` - {`SpikeKit.COLORS`} Color for the embed. Must be in the enum; see code for options. Default is `COLORS.PURPLE`_
+ _Upcoming: `function throwErr(msg, key)` - Replies to a message with a predefined error message._
  + `msg` - {`Discord.Message`} The inbound Discord Message passed to you through a blueprint function.
  + `key` - {`string`} The key in `errors.json` of the error you wish to send. If the key doesn't exist, an `Unknown Error` will be thrown.