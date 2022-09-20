**In short: **

I've tried my best to make sure it's a simple mod where the bulk lies in its actual writing and not the code, but it's good MAS practice to make backups, or to even consider dev installs if you are more involved with creating or testing submods (if you don't do either, backups alone may be fine; use your own judgement.)

Monika does ask nicely for you to make backups, after all!

The MAS wiki can tell you how to [make backups](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#i-want-to-back-up-my-persistent) and [change your saves so they're accessible from the 'game' folder itself](https://github.com/Monika-After-Story/MonikaModDev/wiki/Contributing-Guidelines#bug-fixes-and-new-software-features). 

The MAS discord is always a good place to ask for advice as well:

[![Discord](https://discordapp.com/api/guilds/372766620977725441/widget.png?style=banner1)](https://discord.gg/monika-after-story)

**The longer story:**

- No affection changes at all means this submod shouldn't screw up affection
- Mostly no reliance on important event code (aside from reference checks to see if a important event has triggered)
- Releases are tested personally months ahead of release, and often are tested ahead of time through volunteers as well
- Because it's pretty much all dialogue, it should survive any changes made to MAS unless MAS itself makes large changes to how it handles basic topics