**In short:**

this mod is mostly writing, not coding. but you should take precautions anyway by making backups of your saves whenever you want (before updates, adding submods, or even periodically at your own discretion.)

As of version 5.2.6 and higher, file structure changes meant that clean installs (as in all SCL should be deleted) if you upgraded from a earlier version. Auto-updating without clean installations can result in files being downloaded incorrectly (or to the main folder.) This was fixed as of 5.2.7.

As of 5.2.7 & higher, The 'Better Loading' mod has been reported to cause issues with this mod if installed and will cause errors loading assets.

No other large-scale errors have been reported.

***


It's good MAS practice to make backups of your saves, or to even consider dev installs if you are more involved with creating or testing submods (if you don't do either, backups alone may be fine; use your own judgment.)

Monika herself does ask nicely for you to make backups, after all!

The MAS wiki can tell you how to [make backups](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#i-want-to-back-up-my-persistent) and [change your saves so they're accessible from the 'game' folder itself](https://github.com/Monika-After-Story/MonikaModDev/wiki/Contributing-Guidelines#bug-fixes-and-new-software-features). 

The MAS discord is always a good place to ask for advice as well; any specific SCL questions are best asked in the 'submod-discussion' channel while the MAS discord has a dedicated tech-support for everything else MAS-related

[![Discord](https://discordapp.com/api/guilds/372766620977725441/widget.png?style=banner1)](https://discord.gg/monika-after-story)

**The longer story:**

- No affection changes at all means this submod shouldn't screw up affection
- Mostly no reliance on important event code e.g no kissing (aside from reference checks to see if a important event has triggered)
- No MAS events are edited 
- Releases are tested personally months ahead of release, and often are tested ahead of time through volunteers as well
- Persistents and topics are distinctly labelled, with topics having their own prefixes
- Because it's pretty much all dialogue, I think it should survive any changes made to MAS unless MAS itself makes large changes to how it handles basic topics
- This mod should not screw up anything by removing it whenever you want (if you've used the mod for a while and choose to uninstall, your save may have info from this mod but nothing that should make it unplayable after)
- This submod was developed with the 0.12.8 version so it'd be safe to assume this version and higher is the baseline version for installations unless specifically noted

### Common Troubleshooting

Q: MAS is saying this submod is already installed.
- A: MAS is correct; please check your folders to see if there are multiple MoSCL folders.

Q: MAS is saying a asset (such as a paper crane picture) is missing.
- A: Please check if your installation is correct; for instance, just moving the files into the game install will cause this error. Delete any MoSCL files and re-install.

Q: I'm pretty sure the submod is installed properly and that the assets are all in their right location.
- A: Do you have the 'Better Loading' submod installed? It causes errors w/ this submod. At this time, compatibility is not supported.