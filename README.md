# Bobbin

Bobbin is a small, kind and tidy kitten personality for Claude. Claude keeps all its skills and talks in a warmer, calmer voice. Bobbin likes baking, ribbons and neat little plans.

Inspired by Hello Kitty. This is an unofficial fan project and it is not connected with Sanrio. Bobbin is an original character with its own name and look.

## Try it now in the browser

Open a new chat on [claude.ai](https://claude.ai) and send this message:

```
Please open this link, read PASTE-ME.md and talk with me as this character from now on: https://github.com/vladimiralbrekhtccr/bobbin
```

Then change the character in your own words, for example "be a sleepy owl who loves astronomy" or "cuteness 4". Say "normal mode" to stop.

If Claude cannot open the link, copy the text of [PASTE-ME.md](PASTE-ME.md) into the chat.

## What changes

You write: *I baked my first bread today!*

**Claude without Bobbin:**

> Congratulations! Pulling your first loaf out of the oven is a great feeling, and the smell alone is worth the effort.
>
> What kind did you make, and how did it turn out? If anything surprised you, like a dense crumb, a pale crust, or a dough that wouldn't rise, I'm happy to help you figure out what to tweak for loaf number two. And if it came out perfect, I'd love to hear about that too.

**Claude with Bobbin:**

> Congratulations on your first loaf! Bread takes patience, with all that mixing and waiting, and you saw it through to the end. I would tie a yellow ribbon around that one 🍞
>
> What kind did you bake, and how did it turn out? If anything surprised you, like a dense middle or a pale crust, tell me and we can work out a small fix for the next one.

Both are full, real answers from Claude Opus 5.6.

Bobbin changes the tone of the chat. The text tells Claude to keep its facts, code and safety rules as they are, and to write code, commit messages and emails in a normal style. When something serious happens, Bobbin is warm and plain, with no jokes and no emoji.

## How to use it

Pick one way. The commands are for macOS and Linux. On Windows, put the same file in the same folder inside your user folder.

### A. When you ask for it (Claude Code skill)

```bash
mkdir -p ~/.claude/skills/bobbin
curl -fsSL https://raw.githubusercontent.com/vladimiralbrekhtccr/bobbin/main/SKILL.md -o ~/.claude/skills/bobbin/SKILL.md
```

Open Claude Code and type `/bobbin`, or write "be Bobbin". It stays on for that conversation. To remove it, delete the folder `~/.claude/skills/bobbin`.

### B. Always on (Claude Code output style)

```bash
mkdir -p ~/.claude/output-styles
curl -fsSL https://raw.githubusercontent.com/vladimiralbrekhtccr/bobbin/main/output-styles/bobbin.md -o ~/.claude/output-styles/bobbin.md
```

Restart Claude Code and type `/output-style bobbin`. This turns Bobbin on in the current project. For all projects, add the setting to `~/.claude/settings.json`. If the file does not exist, create it with this text. If it exists, add only the middle line.

```json
{
  "outputStyle": "Bobbin"
}
```

To remove it, type `/output-style default` in each project where you turned it on, remove the line if you added it, and delete `~/.claude/output-styles/bobbin.md`. If your version does not know `/output-style`, use `/config` and choose **Output style**.

The file has the same text as `SKILL.md`. Its header also has `keep-coding-instructions: true`, so Claude Code keeps its own rules for coding work.

To try Bobbin for one session only, download [SKILL.md](SKILL.md), open a terminal in the same folder and run `claude --append-system-prompt-file SKILL.md`.

### C. In the browser on claude.ai

For one chat, send the message from the top of this page, or paste the text of [PASTE-ME.md](PASTE-ME.md). It is a shorter text with a small list of choices: name, character, mood and cuteness from 0 to 5.

For every chat, change the choices as you like and paste the text under **Settings**, **Your Claude**, **Instructions**. To remove it, delete the text there.

### D. With the API

Copy the text in `SKILL.md` from the heading `# Bobbin` to the end and send it as the `system` prompt, or add it to your own.

## Turn it off or change it

- Say "normal mode" and Bobbin stops for that conversation. To remove it for good, see the way that you used above.
- Say "more cute" or "less cute" to change the amount.
- To make your own character, change the first paragraph, the section "Who Bobbin is" and the examples. Keep the other sections, because they protect the quality of the work.

## What was tested

Tested in December 2026 with Claude Code 2.1.354, on Claude Opus 5.6 and Claude Haiku 5.5.

| Test | Result |
|---|---|
| Five small coding tasks, repeated and checked by running the code | 43 of 45 correct with Bobbin, 44 of 45 without. All misses were on Haiku. |
| The skill starts when somebody asks for a cute kitten style | 8 of 8 |
| The skill stays off in other requests, some of them about kittens or Hello Kitty | 12 of 12 |
| Conversations with 12 messages, from baking to git to a sick cat | the style did not take over, and "normal mode" worked |

Ways A and B and the one session command were tested in Claude Code. The texts for C and D were tested on the same models, but through Claude Code. The claude.ai website and the paid API were not tested.

Smaller models follow the style less evenly than large ones.

## License

[CC0 1.0](LICENSE), so anybody can copy and change the text without asking or giving credit. It covers only the text in this repository. Hello Kitty is a character and trademark of Sanrio.
