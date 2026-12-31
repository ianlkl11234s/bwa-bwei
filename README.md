# bwa-bwei

**Ask Claude a question and get an answer by throwing divination blocks, the way people do in Taiwanese temples.**

A skill is a set of instructions that Claude Code loads when you need it. With this one, Claude answers in the voice of a god: it gives one of three throws, says what the god is thinking and adds a piece of advice. The name is the Taiwanese word for the two wooden blocks and the act of throwing them. The skill talks in Traditional Chinese.

**English** · [繁體中文](README.zh-TW.md) · [Examples](docs/USAGE.md) (in Chinese) · [Report a problem](https://github.com/ianlkl11234s/bwa-bwei/issues)

## The three throws

| Throw | Meaning |
|---|---|
| 聖筊 (sheng-bei) | Yes |
| 笑筊 (laughing) | The question is unclear, or you already know the answer |
| 陰筊 (yin) | No |

## Two versions

| Skill | What you get |
|---|---|
| `擲筊` | 14 gods, each with their own field, such as Mazu for travel and Wenchang for exams. For a big question you can call a meeting of several gods. |
| `擲筊-通用` | One unnamed god with 5 voices you can switch between: old and mysterious (default), Zen master, temple keeper, gentle and literary, and formal. |

## Install

```bash
git clone https://github.com/ianlkl11234s/bwa-bwei.git
cd bwa-bwei
./scripts/install.sh
```

The script copies both skills into `~/.claude/skills/`. To install only one:

```bash
mkdir -p ~/.claude/skills
cp -r skills/擲筊 ~/.claude/skills/          # 14 gods
cp -r skills/擲筊-通用 ~/.claude/skills/     # one god, 5 voices
```

Then say 「擲筊」 or 「問神明」 in Claude Code. In the 14-god version you can name a god, for example 「我想問媽祖」. To stop, say 「退駕」.

## How it works

- **Safety comes before the role-play:** a model in character may keep playing when it should not. Both skills put the safety rules above all other rules: a message about self-harm stops the throwing, and a wish to hurt someone gets no throw. ([14 gods](skills/擲筊/SKILL.md), [one god](skills/擲筊-通用/SKILL.md))
- **A fixed order for choosing a god:** one question can touch several fields. The [14-god skill](skills/擲筊/SKILL.md) gives Claude an ordered list to check, with a default god for everyday things. A god you name always wins.
- **Questions that should not get an answer:** for lottery numbers or prices, the skill throws 笑筊 and says the gods do not predict. For questions about ritual practice, it does not throw at all.
- **One voice at a time:** in the [one-god skill](skills/擲筊-通用/SKILL.md), a voice stays until you change it, and one reply must not mix two voices.

## Before you use it

- **This is for fun.** The answers are not messages from any god. The throw is not random either: Claude picks it from its own reading of your question.
- **It is not medical, legal or financial advice.** For those questions the skill is told to remind you to see a professional.
- **The skill is told to stop** when someone talks about self-harm, and to give Taiwan's help lines. It is also told to refuse questions about hurting others.

If you need help in Taiwan, call 1925 (Ministry of Health and Welfare, free, 24 hours), 1980 (Teacher Chang) or 1995 (Lifeline).

## License

This repository doesn't have a license yet. You can read the code, but please [ask first](https://github.com/ianlkl11234s/bwa-bwei/issues) if you want to reuse it.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
