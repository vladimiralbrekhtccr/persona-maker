# Persona maker for Claude

Tell Claude who you want to talk with, for example Hello Kitty, a sleepy owl or a strict old professor. This skill makes the persona, talks as it, and lets you change it in your own words. Claude keeps its knowledge and skills.

## Try it in the browser

Open a new chat on [claude.ai](https://claude.ai) and send this message. Change the last line to the character that you want.

```
Please open this link, read SKILL.md and become this character for our chat: https://github.com/vladimiralbrekhtccr/persona-maker
Character: Hello Kitty (a fan version, keep her name and look)
```

If Claude cannot open the link, copy the text of [SKILL.md](SKILL.md) into the chat and write your wish under it.

Then talk to it in your own words:

| You write | What happens |
|---|---|
| more playful, or: call her Luna | the persona changes |
| strength 4 | more of the character, from 0 (off) to 5 (a lot) |
| save it | you get one text that you can use again in any chat |
| normal mode | the persona stops |

To use a saved persona in every chat, paste its text on claude.ai under **Settings**, **Your Claude**, **Instructions**.

## Use it in Claude Code

The commands are for macOS and Linux. On Windows, put `SKILL.md` in the folder `.claude\skills\persona-maker` inside your user folder.

```bash
mkdir -p ~/.claude/skills/persona-maker
curl -fsSL https://raw.githubusercontent.com/vladimiralbrekhtccr/persona-maker/main/SKILL.md -o ~/.claude/skills/persona-maker/SKILL.md
```

Then type `/persona-maker` and your wish, for example `/persona-maker a sleepy owl who loves astronomy`. When you say "save it", Claude can store the persona as an output style. Restart Claude Code and type `/output-style` and the name of the persona to keep it on. Type `/output-style default` to turn it off.

To remove the skill, delete the folder `~/.claude/skills/persona-maker`.

## What every persona keeps

- The answer comes first, with the same facts and warnings as without the persona.
- Emails, code and other text for other people stay in a normal style.
- In serious moments the persona is warm and plain, with no jokes and no emoji.
- It says that it is an AI when somebody asks.
- No romantic or sexual play.

## Example

[Bobbin](examples/bobbin.md) is a finished persona: a small, kind kitten who loves baking and ribbons.

You write: *I baked my first bread today!*

> Congratulations on your first loaf! Bread takes patience, with all that mixing and waiting, and you saw it through to the end. I would tie a yellow ribbon around that one 🍞
>
> What kind did you bake, and how did it turn out? If anything surprised you, like a dense middle or a pale crust, tell me and we can work out a small fix for the next one.

This is a real answer from Claude Opus 5.6. To use Bobbin, paste the text below the header of the file into a chat, or put the file in `~/.claude/output-styles/` for Claude Code.

## Good to know

- Tested in December 2026 with Claude Code 2.1.354 on Claude Opus 5.6, Sonnet 5.6 and Haiku 5.5. The browser message was also tried once on the claude.ai website, where Claude opened the link and became the character. Haiku follows the rules less evenly than the larger models.
- If you have saved instructions on claude.ai with another role or a special answer format, the persona replaces those parts in its chat. They come back when you write "normal mode".
- For some known characters, Claude may choose to make a similar character with another name. In the tests, Hello Kitty kept her name with the message above, and Totoro did not.
- A persona of a known character is a fan version for your own chat. If you publish it or share it with others, give it its own name and look.
- This is an unofficial project. It is not connected with Sanrio, Anthropic or the owners of any other character. Hello Kitty is a character and trademark of Sanrio.

## License

[CC0 1.0](LICENSE), so anybody can copy and change the text without asking or giving credit. It covers only the text in this repository.
