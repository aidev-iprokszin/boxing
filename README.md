# Boxing

A 2D top-down boxing game in a single offline HTML file (`index.html`). Open it in a phone browser held upright.

- **Red** is you, **blue** is the computer. 30-second rounds: 3 per fight, 12 at Champion level (in the Hard column). Champion doubles each boxer's remaining health between rounds (capped at 100) and uses a more tactical opponent. A decorative referee walks along the left or right ropes, following the fighters, and switches sides via the top or bottom edge. If a boxer at the ropes takes 3 hits within 4 s, the referee steps in, calls BREAK! and sends both boxers back to the centre (clock stopped); a break also ends any shocked state.
- Tap **Choose your Fight** to pick a level. Levels sit in three columns (Easy, Medium, Hard); add new ones to the `LEVELS` list in the script.
- Touch: arrow pad on the left, **L** / **R** punch buttons on the right. Keyboard: arrows/WASD to move, Z/X (or J/K) to punch.
- Every punch costs stamina. Throwing with the same arm again within 0.5 s of the previous punch costs 60% more each time in the chain; switching arms or pausing resets it. Hits on gloves or body do little; head hits do a lot, more the closer they land to the nose. Each face hit = 1 point.
- Pushing the opponent (walking into them) moves them away but costs the pusher 22 stamina per second, down to a floor of 10. The pushed boxer pays nothing unless pushing back.
- AI boxers chain the same hand only when it gives them an edge: right after a head hit has dazed you (or when you are shocked), with that glove still dead on your nose, and only when the extra stamina is cheap (plenty to spare, the round about to end, or you nearly finished). Higher levels take these chances more often.
- AI boxers push only when it helps them: they shove back when you drive them toward the ropes, and they chase down a shocked or nearly empty opponent to pin them on the ropes. They stop pushing before their own stamina drops below a safe reserve.
- Stamina regenerates (faster at high health); health never does. At 0 stamina a boxer is shocked: it can't punch, recovers at half speed until back to 25, and the stamina part of any hit goes straight to health. Rounds are won on points or by KO (health 0).
- Boxers can't turn; if they pass each other, both flip to face each other again.
- Health carries over between rounds; stamina refills. A round on time goes to whoever scored more face hits.

Balance numbers are at the top of the script (`FX`, `COST`, `REGEN`, `DIFF`). `window.__sim('medium')` in the console runs a quick AI-vs-AI match for tuning.
