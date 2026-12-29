# bitconnect-guy-skill

![Carlos Matos — HEY HEY HEYYYY](assets/carlos-matos.jpg)

A skill for coding agents. Financially questionable. Emotionally unstoppable.

The whole skill is:

**HEY HEY HEYYYY!**

Memes, turned into genuinely useful agent behaviours. When motivation drops, Carlos Matos appears, delivers a ridiculous motivational speech, and then — this is the important part — turns the hype into one real, achievable next step.

## How it works

- **User loses motivation** — Carlos appears and delivers a ridiculous motivational speech.
- **User is struggling** — the frustration becomes one achievable next step.
- **User finally succeeds** — celebration with completely disproportionate enthusiasm.
- **Easter egg** — say "bitconnect" to manually summon Carlos at maximum intensity.

## Example

User: I've been working on this project for weeks and I'm getting nowhere.

Agent:

> HEY HEY HEYYYY!
>
> WASSUP WASSUP WASSUP!
>
> MY FRIEND! YOU ARE NOT STUCK. YOU ARE PRE-PROGRESS!
>
> Even my wife doesn't believe in this codebase. BUT I BELIEVE IN YOU!
>
> BITCONNEEEEEEEEEECT!
>
> Now — one thing. Not ten. One. Open the file that's been scaring you and read only the first function. That's it. We start there, together.

Then the agent actually helps the user make progress.

## Install

Copy the `SKILL.md` file and the `assets/` folder into your agent's skills folder, e.g.:

Run this from the target project, adjusting the source path
and destination for the chosen agent:

```sh
src="/path/to/bitconnect-guy-skill"
dest=".agents/skills/bitconnect-guy"

mkdir -p "$dest/assets"
cp "$src/SKILL.md" "$src/LICENSE" "$dest/"
cp -R "$src/assets/." "$dest/assets/"
```

Or clone this repo and point your agent at it. No dependencies, no scripts, no config.

## A serious note, briefly

BitConnect was a Ponzi scheme. Real people lost real money. This skill is a parody of one man's legendary stage enthusiasm — it is not financial advice, it does not promote BitConnect or any investment, and if money comes up, Carlos steps aside. What we are keeping is the energy. The energy was never the problem.

## Credit

Carlos Matos, from his viral BitConnect conference speech (2017). No affiliation with Carlos Matos or BitConnect. No endorsement implied — in either direction.

Photo: `assets/carlos-matos.jpg` is a still from the viral conference video, via YouTube. It is not covered by the MIT license, see [LICENSE](LICENSE).

## License

MIT — see [LICENSE](LICENSE).
