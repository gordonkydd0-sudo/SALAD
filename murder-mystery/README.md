# The Aurora Lodge — a voice-driven murder mystery

A single-file detective game you play by **talking**. You question six people out loud, they
answer out loud in six different voices, and the county police radio talks in the background
while you work.

Open `murder-mystery/index.html` and you are the only police officer on a mountain for six hours.

```
Case 24-0117 · Aurora Lodge, Cairn Range
23:52 — the night porter finds Elias Kovar, investigative journalist,
at the foot of the north tower stairwell. The pass is under nine metres
of snow. Relief arrives at 06:10. Nobody can leave.
```

## Playing it

| | |
|---|---|
| **Speak** | Hold the round mic button — or hold **SPACE** — and ask your question the way you'd ask it in a room. Let go and they answer aloud. |
| **Type** | Same input box, same parser. Everything still answers with voice. |
| **Move** | Click a room on the floor plan, or say *"go to the drying room"*. Amber dots mark rooms with something you haven't touched. |
| **Work the scene** | Every location has actions — examine the body, cast the boot prints, pull the door-access log. |
| **Work the radio** | *"Control, I need a pathologist on the body"* · *"request a grid search below the deck"* · *"send the laptop to the technical unit"*. Lab results take real case-time to come back. |
| **Listen in** | The 📻 button opens the police scanner. County traffic — pathology, forensics, the mountain team — plays under your investigation and some of it is worth hearing. |
| **Break a story** | Put evidence in front of the right person. Their **composure** falls; at zero they stop performing. Repeat yourself or accuse without paper and their **guard** rises until they stop talking. |
| **Charge** | *Make the arrest* — a name, a weapon and a reason. The prosecutor only runs it if the paper holds it up. |

Every question costs three minutes of a six-hour night. The clock is the antagonist.

## What's in the case

- **Six people** — a lodge manager, a surgeon, a venture investor, a ski guide, a chef and the
  victim's ex-wife — each with their own topics, their own read on everybody else, their own
  secret, and their own reaction to each of the twenty-two exhibits.
- **Four of them are lying to you about something that isn't the murder.** Each of those lies has
  a specific piece of paper that breaks it, and a monologue behind it.
- **A real chain of deduction**: it is not a fall → he was sedated → the weapon went over the rail
  → the glove in its thread is the wrong kind of glove → the coat on the hook was worn by the
  wrong person → the call to London at 21:58 asked for a chapter *by number*.
- **Endings that depend on your file, not your guess.** The right name with thin evidence gets
  released at noon.

## Technical notes

Vanilla HTML/CSS/JS in one file, no build step, no network calls, no dependencies.

- **Voice out** — `speechSynthesis`, cast automatically across the browser's available English
  voices with per-character pitch and rate. Radio traffic is mixed under a WebAudio static bed
  with squelch blips on either end.
- **Voice in** — `webkitSpeechRecognition` (Chrome/Edge; Safari and Firefox fall back to typing,
  and everyone still speaks to you). Speech recognition needs a secure context: open the page over
  `https://` or `localhost` — `file://` will refuse the microphone. `python3 -m http.server` in
  this directory is enough.
- **Dialogue engine** — keyword-scored intent matching against per-character topic tables, with
  response variants gated on evidence held, story flags and composure. Presenting an exhibit routes
  through a per-character reaction table; asking about another suspect routes through a per-character
  opinion table.
- **Time** — delayed lab results are queued against the case clock and delivered when your own
  actions push the clock past them, so ordering your requests early is the real skill.

Tested in Chromium at desktop and phone widths.

<details>
<summary><b>Spoilers — the solution</b> (don't open this before you've played)</summary>

**Mira Kovar**, with the **brass telescope counterweight**, to bury **Chapter 11**.

Kovar's book let the surgeon and the investor believe it was about them. The last chapter was
about the source that made Mira Kovar famous eleven years ago and that she invented; a baker named
Petr Halas went to prison on it and died there. Kovar meant to tell her himself, on the deck, that
night — the notebook on the body says so.

22:10 she crushes two of her own zolpidem into the whisky he leaves on the landing table. 22:58 the
announced generator test kills the door logs for nine minutes; she takes Teo Brandt's red guide
parka off hook four. 23:03 Ingrid Palme, smoking on the deck below, watches a small figure in a
staff parka climb the outer stair. 23:05 she unscrews the counterweight — tearing her powdered
darkroom glove on the thread — and hits him once from behind. The weight goes over the rail, the
body goes down the stairwell to look like a fall, the glass goes with her. 23:29 her own door opens
for the first time that night.

The other three lies: Sabine Roux was in the cellar with Teo Brandt and the missing wine; Anton
Vellich went to Room 12 at 21:30 to buy chapter nine and was recorded doing it; Ingrid Palme was
outside the whole time and said nothing.
</details>
