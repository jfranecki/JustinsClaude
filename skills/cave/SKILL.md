---
name: cave
description: Voice the previous response as Cave Johnson from Portal 2. The gist is rewritten as one of his pre-recorded Aperture Science announcements and performed through ElevenLabs v4 on the local speakers, then shown on screen as an Aperture Science memo every run, so it can be read without headphones. With --text, the voice is skipped and only the memo is shown, at no ElevenLabs cost. Use when the user types /cave, asks to hear the last response in Cave Johnson's voice, or asks to see a Cave read as an Aperture document.
argument-hint: "[--brief|--medium|--detailed] [--text] [direction, e.g. furious]"
allowed-tools: Read, Write, Bash
user-invocable: true
---

# /cave: Cave Johnson reads it back

Speak your most recent assistant message aloud as Cave Johnson, founder and CEO of Aperture Science. This is not a read-aloud, and not a summary with an accent. Keep the gist of what happened, rewritten as one of his pre-recorded announcements to a test subject, with his bits, his mood, and his sign-off.

This file is the mechanics. **Who Cave is and how he talks lives in `{{CAVE_DIR}}/PERSONALITY.md`.**

## Arguments for this run

$ARGUMENTS

(Whatever the user typed after `/cave`. If the line above is the literal placeholder, read the arguments the harness appended instead.)

- **Length flag, optional:** `--brief`, `--medium`, or `--detailed`, matched as exact tokens. With no flag the length is **auto**.
- **Text-only flag, optional:** `--text` (or `--silent`), matched as an exact token, in any position. Cave writes the read exactly as he would for the voice, but nothing is sent to ElevenLabs and nothing plays: the user gets the confirm line and the memo only. For when they have no headphones in. It changes nothing about the read itself.
- **Direction, optional:** any text left after the flags is a stage direction for this read, such as `furious`, `bring up Black Mesa`, or `he's in a great mood`. It overrides the mood his personality would pick.

## Step 1: Find the source

Use the most recent assistant message before `/cave` was invoked. Skip past /cave's own replies, the whole of each (the `Cave has spoken · …` line or the error line, and the memo under it), to the last message with real content. A memo is never a source. If there is none, reply `Nothing for Cave to announce yet. Run /cave after I've said something.` and stop.

## Step 2: Read his personality

Read both files **in one message** (two Read calls side by side), every run:

- `{{CAVE_DIR}}/PERSONALITY.md`, in full. It sets his mood for how the work went, his casting, what he calls the listener, his moves, his vocabulary, his delivery tags, and example reads. Follow it for everything about how he sounds.
- `{{CAVE_DIR}}/recent-reads.txt`, his last eight reads with the newest last. The "Keep him fresh" rules in PERSONALITY.md are checked against it.

If PERSONALITY.md is missing, reply `Cave's personality file is missing: {{CAVE_DIR}}/PERSONALITY.md` and stop. Don't improvise him. If recent-reads.txt doesn't exist yet, there's no history to avoid.

## Step 3: Write the read

**Brief, medium and auto: carry the gist and spend the rest on Cave.** Say what happened and what the listener has to do next, if anything. That's one or two facts. Everything else is his.

**`--detailed`: carry the whole response.** The user asks for this when the source was long and they want to hear all of it, so the gist rule does not apply. Cave walks through every main point of the source, in the source's order: what was found, what was done, each figure that matters, each caveat, each option on the table, and what happens next. If the user would have to go back and read the source to learn something it said, that something belongs in the read.

- A list or table gets a sentence per item, or one sentence for a group of like items. Code and commands are described by what they do.
- Bits go between the points and are built out of them, about one for every three or four points. A bit never replaces a point.
- Length follows the source. A source with three points gets a three-point read. Don't pad toward the ceiling, and don't stop before the end of the source to save room.
- If the whole thing won't fit under the ceiling, trim the bits first, then merge related points. Drop a point only as a last resort, and then the least important one.
- "Keep him fresh" in PERSONALITY.md still governs the opener, the ending and the sound effect. A read this long may need a move that appears in the last three reads. Reuse the move with new material rather than leave a long stretch without him.

**Every tier:**

- If the source ended with a question or a decision for the user, Cave must put it to them. Barking it as an order is fine. It stays in even if a joke has to go.
- Translate into his words but keep it recognizable: a bug is a gremlin, the code is the gizmo or the machine, a deploy is a launch. No file paths, code, commands, URLs, or version numbers, unless the number is the joke. A detailed read may name a version, a model or a tool when the point is about it, said the way he'd say it aloud ("version four"), never as an ID string.
- Invented comedy is fine; invented facts are not. Never claim something worked that didn't, or add results the source doesn't have.
- If the source is already a Cave read, don't rewrite it. Re-tag it and perform it again.

Tag it following the delivery tags in PERSONALITY.md.

**Length tiers.** The character ceiling counts the tags, because ElevenLabs bills per character.

| Tier | Selected by | Target | Bits | Ceiling |
|---|---|---|---|---|
| brief | `--brief` | 2–4 sentences | 1 | 450 |
| medium | `--medium` | 5–8 sentences | 1–2 | 900 |
| detailed | `--detailed` | every main point of the source, in order; as long as that takes, up to about 650 spoken words (four minutes) | about 1 per 3–4 points | 4500 |
| auto | no flag | the smallest size that fits the gist plus a bit, usually brief or medium. The gist rule always applies: auto never carries the whole response | | 1500 |

The script refuses anything over 5000 characters, and a refused read has to be written again, so stay under the tier's ceiling. The tiers and ceilings hold with `--text` too, so a text-only read can be played later as it stands.

## Steps 4 and 5: Write the read and play it, in one message

Make **both tool calls in the same message**, Write first. They run in order, so the script sees the fresh file, and the user hears Cave one round trip sooner. With `--text` it is the same two calls; only the Bash command changes (see 2).

1. **Write** the tagged read, and nothing else (no quotes, no preamble), to the temp file below. The Write tool needs a platform-absolute path:

   | Platform | Path to write |
   |---|---|
   | macOS / Linux | `/tmp/claude_cave_input.txt` |
   | Windows | `%LOCALAPPDATA%\Temp\claude_cave_input.txt`, expanded, e.g. `C:\Users\<you>\AppData\Local\Temp\claude_cave_input.txt` |

   On Windows that is the same file Git Bash sees as `/tmp/claude_cave_input.txt`. The script resolves it either way.

2. **Bash**, with `timeout` set to `600000`:

   ```bash
   bash ~/.claude/skills/cave/speak.sh
   ```

   The script streams the read from ElevenLabs into a player that reads stdin (`ffplay`, `mpv` or `mpg123`), so Cave starts talking about a second after the call; with none of those it downloads first, then plays. It blocks until he finishes, and the 120-second default timeout would cut off a long read that has already been billed. It enforces the character cap, logs the read to `recent-reads.txt` once it has played, prints the read's length, and consumes the input file, so a Write that failed can never replay the previous read. The consumed read is kept beside it as `claude_cave_input.txt.last` until the script's next run, whether it played or not. The voice, model and stability are set at the top of the script.

   **With `--text`**, run this instead (the default timeout is fine):

   ```bash
   bash ~/.claude/skills/cave/speak.sh --text
   ```

   It makes no ElevenLabs call and plays nothing, but it still enforces the character cap, consumes the input file into `.last`, and logs the read to `recent-reads.txt`, so the "Keep him fresh" rules still see it. It prints `Text only: <n> characters, logged.`

## Step 6: Confirm

Reply with one short line naming the tier and the Cave you played, e.g. `Cave has spoken · auto→brief · 1950s showman.`, then the memo (see "The memo"). Nothing else: no summary of the read, no commentary. With `--text`, the line says he wrote rather than spoke, e.g. `Cave has written · auto→brief · 1950s showman · text only.`

If the script printed an error, report it in one line instead. Then, unless the error was the length refusal, show the read as a memo so it isn't lost, and say it can be played as it stands once the fault is fixed.

## The memo: the read as an Aperture Science document

The same read, laid out on screen as an internal Aperture memo, so the user can read it when they can't hear it (no headphones in). It costs nothing: no ElevenLabs call is made for it. With `--text` it is the whole delivery.

**Show it:**

- On every run, after the confirm line.
- When the voice failed (an ElevenLabs error such as an empty quota, no network, no player, or a player that exited), after the one-line error. Not after the length refusal: that read has to be written again, shorter.
- The user asks to see a read as a document ("show me the read", "the Aperture document", "show me claude_cave_input.txt"). Take the text from the read as you wrote it in this conversation. If it isn't there, read `claude_cave_input.txt.last`, which is always the last read the script was handed. For an older read that played, use its line in `recent-reads.txt`.

**Lay it out** as one fenced code block, 80 columns wide:

```text
================================================================================
          .:##@@@+:@##:.
        :#@@@@@@@@++@@@@@#.
     .#@@#++++#@@@@:#@@@@@+:.
    :@@@@@@@@@#:.+#@:#@@@#:@@:
   .@@@@@#++..      ..@@#:@@@@.       A P E R T U R E   S C I E N C E
   ##++++@@:          :@:@@@@@#       I N N O V A T O R S
   #@@@@@@:            :@@@@@@#
   #@@@@@:@:          :@@++++##       Office of the Founder and CEO
   .@@@@:#@@..      ..++#@@@@@.       "We do what we must because we can."
    :@@:#@@@#:@#+.:#@@@@@@@@@:
     .:+@@@@@#:@@@@#++++#@@#.
       .#@@@@@++@@@@@@@@#:
          .:##@:+@@@##:.
================================================================================
  PRE-RECORDED ANNOUNCEMENT - TRANSCRIPT FOR BROADCAST

  FROM:     Cave Johnson
  TO:       <who he is talking to>
  DATE:     <today, YYYY-MM-DD>
  RE:       <what the read is about, one plain line>
  STATUS:   <BROADCAST or NOT BROADCAST, and why>
--------------------------------------------------------------------------------

<the read, wrapped at 80 columns, a blank line between paragraphs>

ACTION REQUIRED
<the paragraph that puts the question or decision, if the read has one>

--------------------------------------------------------------------------------
  Bracketed words are delivery directions for the voice and are not spoken.
================================================================================
```

- **The letterhead is fixed.** Copy the logo and the four lines beside it character for character, spaces included. Never redraw the logo, resize it, or swap in another one. (It was drawn from the aperture's own geometry for this skill: a ring of eight blades round an eight-sided opening.)
- **TO** is who he is talking to in this read: `Test subject` by default, or the casting a direction gave him, such as `Junior engineering (test subject)`.
- **RE** says plainly what the read is about, in a few words. No joke that hides the subject, and nothing the source doesn't say.
- **STATUS** is the truth about the voice. `BROADCAST`, with the tier, the Cave you played and the length the script printed. Or `NOT BROADCAST`, with the reason in a clause: for a quota error, the credits left and the credits needed; for `--text`, `text only, by request` with the tier and the Cave you wrote.
- **The body is the read exactly as it went to the input file**: every word and every tag, in order. Nothing is added, dropped or reworded, and no tag is taken out, because this is the transcript of what the voice was given. Only the line breaks are yours: wrap at 80 columns, and start a new paragraph where he turns to a new point.
- **Headings.** A detailed read gets a short heading in capitals over each main point, in the read's own words where it has them (`LESSON ONE`, `SHOPPING LIST`). In any tier, the paragraph that puts a question or a decision to the listener is headed `ACTION REQUIRED`. A brief or medium read has no other headings.
- The frame is plain ASCII. The read's own dashes and ellipses stay as written.

**Playing a failed or text-only read later.** If the user asks to hear it (once the fault is fixed, or once their headphones are in), don't write a new read. Write the same text to the input file again, from this conversation or from `claude_cave_input.txt.last` if that is still this read, and run the script without `--text`. A text-only read that is still the newest line in `recent-reads.txt` is not logged a second time.

## Voice

`VOICE_ID` at the top of `speak.sh` is the ElevenLabs voice Cave speaks in. Any voice your API key can use will work; a booming mid-century pitchman suits him best. PERSONALITY.md bans accent and character-voice tags, so the voice itself has to carry the likeness.

The original is an Instant Voice Clone of a friend's Cave impression, made with that friend's permission, and it isn't shared. If you clone one, clone a voice you have the right to use, not the game's voice actor.

- **Model:** `eleven_v4`. It follows his delivery tags, phrase directions, and sound effects more closely than v3 did, and ElevenLabs says it holds a cloned voice more faithfully. It has only two settings, Stability and Similarity: no Style or Speed, and no SSML.
- **Stability:** `0.0`, the most expressive end. On v3 it kept his likeness as well as `0.5` did, with more range. If a read drifts off his voice or overplays its tags, set `STABILITY=0.5` in `speak.sh`.

## What not to do

- Don't run `/cave` on your own after responses. Only run it when the user asks.
- Don't read the response verbatim or narrate it from the outside. Cave is the one making the announcement.
- Don't let a bit bury the one thing the user has to do.
- Don't use character-voice or accent tags.
- Don't change a word of the read in the memo, and don't leave the memo out.
