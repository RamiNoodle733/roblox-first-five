# Do players stay long enough to see your thumbnail happen?

**First Five · [Rami Abdelrazzaq](https://github.com/RamiNoodle733) / A2-OZOLL**  
Free for Roblox developers. No sign-in, API key or Studio plugin.

**[Download First Five](https://github.com/RamiNoodle733/roblox-first-five/archive/refs/heads/main.zip)** · [Read the skill](roblox-first-five/SKILL.md) · [Inspect the single HTML file](roblox-first-five/assets/first-five.html)

Suppose the thumbnail shows a train smashing through a station. On a fresh server the train arrives at 2:45. In the fictional example here, 69% of new players were still playing at 2:30 and 50% at 3:00. The chart cannot tell you exactly how many saw the train. It gives you a good reason to try the first crash earlier.

## Try it in a browser

Open [first-five.html](roblox-first-five/assets/first-five.html) locally in a browser. On GitHub, download that one HTML file and open the saved copy. Change the example's **165** seconds to **45**. The outlined bars show the readings on either side of that moment. The blue bar marks the end of the selected interval.

Use **Open Roblox CSV** to load one total *New user first session retention* export from [Creator Hub's Engagement analytics](https://create.roblox.com/docs/production/analytics/engagement). Use 30-second readings starting at join. Add the number of seconds from joining to the first big moment in a test run. Optionally open a gameplay recording, enter where the join starts in that recording and click a bar to jump to the beginning of that interval.

The viewer has no server. The CSV and recording stay in your browser. Inspect the experiment prompt before pasting it into any AI service. It includes percentages and timing.

## Try it in a coding agent

Extract this folder. Point your agent to your game source and the total CSV. Paste this.

```text
Read roblox-first-five/SKILL.md. My thumbnail promises [what happens].
Trace a new player's first chance to do that and the moment they see the result.
Use my local retention CSV. Show the two readings around that time, the biggest
30-second loss, and where the wait is in the code. Compare a fresh server
with one already running. Design one playable test. Leave my source unchanged.
```

Try the local calculator without your game first. It uses Python 3.10+ with no packages.

```sh
python roblox-first-five/scripts/first_five.py --demo --at 165
python roblox-first-five/scripts/first_five.py "retention.csv" --at 85
```

The first command uses fictional values. The second uses your own file. The calculator reports all tied peak intervals. The viewer highlights the first. A flat curve has no drop. The viewer and calculator inspect the first five minutes. A server clock can begin well before a specific player joins. Changing an example time does not predict the outcome of a change to your game.
