# Boxing

A 2D top-down boxing game in a single offline HTML file (`index.html`). Open it in a phone browser held upright.

- **Red** is you, **blue** is the computer. 1-minute rounds: 3 per fight, 9 at Pro level (in the Hard column). Pro heals each boxer by half their remaining health between rounds and uses a more tactical opponent. A decorative referee walks along the left or right ropes, following the fighters, and switches sides via the top or bottom edge.
- Tap **Choose your Fight** to pick a level. Levels sit in three columns (Easy, Medium, Hard); add new ones to the `LEVELS` list in the script.
- Touch: arrow pad on the left, **L** / **R** punch buttons on the right. Keyboard: arrows/WASD to move, Z/X (or J/K) to punch.
- Every punch costs stamina. Throwing with the same arm again within 1.2 s costs 60% more each time in the chain; switching arms or pausing resets it. Hits on gloves or body do little; head hits do a lot, more the closer they land to the nose. Each face hit = 1 point.
- Pushing the opponent (walking into them) moves them away but costs the pusher 22 stamina per second, down to a floor of 10. The pushed boxer pays nothing unless pushing back.
- Stamina regenerates (faster at high health); health never does. Stamina to 0 from a hit loses the round, health to 0 is a KO.
- Boxers can't turn; if they pass each other, both flip to face each other again.
- Health carries over between rounds; stamina refills. A round on time goes to whoever scored more face hits.

Balance numbers are at the top of the script (`FX`, `COST`, `REGEN`, `DIFF`). `window.__sim('medium')` in the console runs a quick AI-vs-AI match for tuning.
