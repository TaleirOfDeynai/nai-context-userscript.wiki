### How does this work compared to vanilla NovelAI?

It should be generally compatible except with lorebooks that rely on *very* specific behaviors to do some kind of crazy meta-programming.

In particular:

- Comment removal is normalized for all entries, including ephemeral entries.
  - A comment is any line that starts with `##`, btw.
- The text of an entry used for keyword searching is normalized.
  - NovelAI includes the prefix/suffix for lorebook entries but not the story.  It was normalized to apply the lorebook behavior to the story as well.
  - I'm considering changing this to do the opposite instead, because a regular expression like `/^## .+$/m` can fail to match because of the prefix adding more before the line.  It *felt* like bad UX, seeing my comment in the lorebook editor right at the beginning of the entry but the matcher says "no" ...but this is also a much bigger, *breakier* change.
- Trimming should never leave behind dangling whitespace that would create inconsistency with the prefix/suffix.  If it ever does, let me know.
- The "token" trimming level currently just separates by words in a Eurocentric way.  That trim-level won't work all that well with Japanese (sorry Genji!) or other languages that lack space-separation between words.
- Entries can never be inserted into the prefix or suffix of other entries; the entry will be shunted to before/after the prefix/suffix instead.
- In the case of multiple entries with the same insertion priority, it can use extra information gathered from cascade activations to break those ties a little more intelligently.  It will try to place cascade activations after the entry that triggered them.
  - But again, **only where the insertion priority is equal to other entries**...
  - Except when using [weighted-random selection](https://github.com/TaleirOfDeynai/nai-context-userscript/wiki/Feature:-Weighted-Random-Selection).

### What happens if it breaks?

The script uses Greasemonkey's `GM.notification` permission to inform you with a message.  It will let you know it can't work, but you will probably have to open the developer's console to see the specific reason as to why it didn't work.

If it broke in a detectable way, it will attempt to recover by deferring to the vanilla NovelAI behaviors.  Hopefully, those won't also break!

### It broke; pls fix?

If the script has broken and I have not yet addressed it, please do one of the following:

- Open an issue here.
- Ping me in NovelAI's Discord; the `#community-research` channel is probably most appropriate.  I'm on there as "Taleir".

It will just break from time-to-time and I will try to fix it so long as I'm still trying to use NovelAI, but there may be periods where I'm taking a break from it, so I may need to be notified of breaking updates to the client.

NovelAI is using Webpack and although they did add some configuration to reduce the amount of work needed to maintain the hooks (at my request, thanks much!), it still sometimes changes the module IDs and I have to go manually update them.

And the NovelAI devs are also completely free to change their entire private API if they want, breaking this entirely.  I'll try to keep up as long as I have interest and the ability, but until they get their official scripting API going, there is just this annoying maintenance overhead we're all going to have to cope with.

### Can I see how my entries are scoring with the weighted-random selection?

You can enable debug logging in the [configuration options](https://github.com/TaleirOfDeynai/nai-context-userscript/wiki/Configuration-Menu#options) and open your browser's dev console, usually with the F12 key.  You should see a "Console" tab somewhere; this is where the debug information will be logged.

Go to your story in NovelAI, open the "Advanced" tab in the right sidebar, and hit the "Current Context" button.  This will trigger the context builder and spew information onto the console.

Look for log entries prefixed with `[Weighted Selection: <Root>]` or similar (it may say something besides `<Root>` if you're using sub-contexts).  Entries that qualify for random selection will be presented with their score at the time they were selected:

`[Weighted Selection: <Root>] Selected "Taleir - Description" with score 30.94.`