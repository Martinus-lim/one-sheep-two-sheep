## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Turn right | `Space` or `Enter`, or click anywhere | Tap anywhere |
| Pick the highlighted button | Press `Space` briefly or `Enter`, or click the button | Tap the button |
| Move to the next button | Hold `Space`, or press `Tab` or an arrow key | Tap the button you want |
| Pause | Hold `Space`, or press `P` or `Esc`, or click the pause button | Tap the pause button |
| Sound on or off | `M`, or click the speaker button | Tap the speaker button |

## Tools

Claude Code (Opus 5.6, Fable 5.2)

## Prompt

Make a dreamy one-button puzzle roguelike for the browser, seen from above. Sheep walk by themselves across small islands in a night sky. A tap makes the sheep turn right at the next cell. A sheep blocked by a fence or the edge turns right by itself, so a tap there sends it back. Guide them to a moon door, and count as many sheep as you can before you wake up.

Rules:
- A sheep that steps into the sky becomes a cloud you can walk on. A sheep caught in a bramble becomes a wool cell. Losing a sheep is how you build the path, so the puzzle is where to lose it.
- Reaching the door counts one sheep, gives you one more, and brings the next island.
- The dream ends only when no sheep are left. There is no timer, but a sheep that walks too long falls asleep and leaves nothing behind.
- Always mark the cell where a tap would turn the sheep, and the cell where its path ends.
- At a blocked cell, also mark the wall and the way the sheep will turn by itself, and explain it in one line the first time.

Generate each island for the number of sheep the player has left, and check with a solver that it can be crossed. Walk a little faster after each door.

Let the player pick up stardust. Every sixth island is a meadow shop where stepping on an item buys it. Between dreams, stardust buys permanent upgrades in the same way.

Teach with island shapes, not text. On the first island the first sheep falls without any input and the second one walks over its cloud.

Use flat pastel art, lettering drawn like yarn, soft weather, a lullaby that follows the steps, and a heavy thump when a sheep lands. Build one HTML file with Canvas and Web Audio, with all art and sound made in code. Support keyboard, mouse and touch, upright and wide screens, and Korean, English, Japanese and Chinese.

## Tips

- Keep the rules in one pure simulation with a fixed step and a seed. The arrow on the board, the path preview, the bots and the real turn all call the same functions, so the screen cannot promise a turn that does not happen.
- A correct arrow can still confuse. Players saw the arrow jump to a U-turn at walls, because nothing showed the automatic turn that comes first. Show the default as well as the choice.
- Build islands against the sheep that are left. `Solve.solve` finds the fewest sheep an island needs, and the generator only accepts islands the current flock can afford.
- The feel of a one-button game is in when a tap counts. Test bots that press early, on time and late. Count refused taps as well as scores, because a late tap that is refused right before a fall feels unfair.
- Extra starting sheep hardly changed the results in bot tests, because they were spent early while there were plenty. A rescue at the very end cost the same and helped much more.
- If an upgrade says it saves the last sheep, check it against every way a sheep can be lost.
- The counting line is different in every language, so each one has its own `count` function in `TEXT`. The title is stroke data drawn separately for each language, because one line of Japanese has about twice as many letters as Korean.
- For several languages, test more than overflow. Also measure how far text was shrunk, whether a word was split, and the longest number line.
- Losing focus and being hidden are different events. Click outside the frame, come back, and check the music by itself, because sound effects can hide that it stopped.
- Tune with bots on fixed seeds, then measure again on new ones. Bots cannot tell you whether the game is fun.
- Settings to change first are in `Sim.CONFIG`: step speed, steps before sleep, shop spacing and upgrade prices.
- To try next: a second kind of sheep that turns left, and a daily dream with the same seed for everyone.
