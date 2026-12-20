# Boxing

A 2D top-down boxing game in a single offline HTML file (`index.html`). Open it in a phone browser held upright.

- **Red** is you, **blue** is the computer. 30-second rounds: 3 per fight in the Rookie column, 6 in the Trained column, 12 in the Champion column. Champion doubles each boxer's remaining health between rounds (capped at 100) and uses a more tactical opponent. A decorative referee walks along the left or right ropes, following the fighters, and switches sides via the top or bottom edge. If a boxer at the ropes takes 3 hits within 4 s, the referee steps in, calls BREAK! and sends both boxers back to the centre (clock stopped); a break also ends any shocked state.
- Four more Champion fights in the Champion column (same 12 rounds, health doubling and referee), each against a different boxing style:
  - **Out-Boxer**: works at the end of its reach, steps back out after each long shot, slips punches lined up on its head and circles off the ropes. Faster feet and cheaper punches, but lighter hits.
  - **Swarmer**: walks into the pocket, weaves side to side, throws fast alternating punches and body shots (wide of your guard, onto the shoulder) and pins tired opponents on the ropes. Best stamina recovery.
  - **Slugger**: plods forward and waits for one clean shot. Hits much harder, but each punch costs more stamina and its footwork is slower.
  - **Boxer-Puncher**: boxes from outside while you're fresh, then switches to fighting inside with real power once you tire, get hurt, reach the ropes, or it is behind late in a round.
  The same four styles are also in the Rookie (Easy) and Trained (Medium) columns, with those levels' rules (3 rounds for Rookie, 6 for Trained, no referee) and weaker skills: slower reflexes and aim, fewer slips and counters, a slower punching tempo for the Swarmer and Boxer-Puncher, and smaller stamina/footwork perks (punching power stays). Settings are in `TIERS`. In sims each one usually beats the plain opponent of its own level and usually loses to the plain opponent one level up.
  The styles are in `STYLES` in the script (body traits: power, punch cost, speed, stamina recovery; plus a ring plan). AI-vs-AI sims against the Champion AI over 60 matches each: Champion 52%, Out-Boxer 58%, Swarmer 52%, Slugger 72% (mostly by KO), Boxer-Puncher 63%.
- Tap **Choose your Fight** to pick a level. Levels sit in three equal-height columns: Rookie (green, Easy settings), Trained (orange, Medium settings) and Champion (red). The plain Hard level is no longer offered. Add new levels to the `LEVELS` list in the script.
- Touch: arrow pad on the left, **L** / **R** punch buttons on the right. Keyboard: arrows/WASD to move, Z/X (or J/K) to punch.
- Double-tap a direction (pad or keys) to leap a short way in that direction. A leap costs 12 stamina and can't be used while shocked or stunned.
- Every punch costs stamina. Throwing with the same arm again within 0.5 s of the previous punch costs 60% more each time in the chain; switching arms or pausing resets it. Hits on gloves or body do little; head hits do a lot, more the closer they land to the nose. Each face hit = 1 point.
- Pushing the opponent (walking into them) moves them away but costs the pusher 22 stamina per second, down to a floor of 10. The pushed boxer pays nothing unless pushing back.
- AI boxers chain the same hand only when it gives them an edge: right after a head hit has dazed you (or when you are shocked), with that glove still dead on your nose, and only when the extra stamina is cheap (plenty to spare, the round about to end, or you nearly finished). Higher levels take these chances more often.
- AI boxers push only when it helps them: they shove back when you drive them toward the ropes, and they chase down a shocked or nearly empty opponent to pin them on the ropes. They stop pushing before their own stamina drops below a safe reserve.
- Stamina regenerates (faster at high health); health never does. At 0 stamina a boxer is shocked: it can't punch, recovers at half speed until back to 25, and the stamina part of any hit goes straight to health. Rounds are won on points or by KO (health 0).
- Boxers can't turn; if they pass each other, both flip to face each other again.
- Health carries over between rounds; stamina refills. A round on time goes to whoever scored more face hits.

Balance numbers are at the top of the script (`FX`, `COST`, `REGEN`, `DIFF`). `window.__sim('medium')` in the console runs a quick AI-vs-AI match for tuning.
