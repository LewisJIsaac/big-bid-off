# Big Bid Off

A Christmas auction draft game for 2 to 4 players, on one device or online with a phone each. Everyone gets the same 20 quid, you take turns putting things up for auction, and you outbid each other until everyone has five picks. Then the game reveals whose five were actually best.

**Play it here: https://lewisjisaac.github.io/big-bid-off/**

No download and no sign-up. It works on a phone, a tablet or a laptop.

![A four-player auction on a laptop](screenshots/game.png)

## What you need

- 2, 3 or 4 players. Teams work too.
- Either one screen everyone can see (pass a phone round, or use a laptop or the telly), or a phone each with **Play online**.
- Around 3 minutes per player for each category. A 2-player game of 8 categories takes about 45 minutes.

## Setting up a game

1. Open the link.
2. Choose **2, 3 or 4 players**.
3. Type in the names, or keep Team Red, Team Green, Team Gold and Team Frost.
4. Pick your categories. Tap a card to turn it on or off, or use the quick buttons:
   - **Random 6 / 8 / 12** picks a random mix.
   - **All Christmas** or **All wildcards** picks a whole section.
   - **Shuffle the order** mixes up the running order.
5. Press **Start the auction**.

The pot is fixed: everyone gets **20 quid per category**, and it resets for the next one.

![The setup screen](screenshots/setup.png)

## Playing online

Everyone can play on their own phone, wherever they are.

**To host:**
1. Open the link and tap **Play online**.
2. Choose the number of players and the categories, and type your name.
3. Tap **Create a room**. You get a 4-character room code and a link.
4. Tap **Copy link** or **Share** and send it to the other players, for example on WhatsApp.
5. When every seat is filled, tap **Start the game**.

**To join:**
1. Open the link you were sent. Or open the game, tap **Play online** and type the room code under **Join a game**.
2. Type your name and tap **Take a seat**.
3. Wait for the host to start.

**During the game:**

- Only the player whose turn it is sees the bid buttons. Everyone else sees who the game is waiting for.
- The Sold tag, sounds and score reveals happen on every phone at the same time.
- If nobody else can afford to bid, the lot sells straight away.
- Anyone who has lost connection shows as **Away**.
- If your phone locks, the page reloads or you tap **Leave**, open the link again and you go straight back to your seat. The start screen also has a **Rejoin** button for your last room.
- At the end, the host can tap **Play again** to take everyone back to the room with the same players and categories.

Online play has no Undo, and the Elf on the Shelf always does Santa's judging so every phone sees the same verdict.

![The online lobby on three phones](screenshots/online-lobby.png)

![The same moment of an online game on three phones](screenshots/online-game.png)

## How a category works

Each category is its own mini auction.

1. **Nominate.** Whoever's go it is picks anything from the pool and names an opening bid of at least 1 quid.
2. **Round the table.** Bidding goes round the other players in order. On your turn you either raise or pass.
3. **Pass and you're out.** Once you pass, you're out of that lot. Bidding carries on between whoever's left.
4. **Sold.** When everyone else has passed, the last bidder pays what they bid and the item goes in their stocking.
5. **Next nominator.** The turn to nominate moves round the table.
6. **Five each.** The category closes when everyone has five items.

You always have to keep 1 quid back for every empty slot, so nobody gets stuck. With 20 quid and five slots, the most you can open with is 16. The game shows each player their limit.

Handy controls:

- **-1, +1, +2, +5 and Max** change the bid quickly. On a laptop you can also type a number and press Enter.
- **Undo** takes back the last move if someone tapped the wrong thing.
- **Back** takes you to the start screen. The game is paused, not lost: press **Carry on** to pick it up exactly where you left off.
- **Sound on / Sound off** turns the gavel, sleigh bells and jingles on or off.

## How the winner is decided

When a category closes, every item is revealed with its score.

| Scoring | How it works |
| --- | --- |
| The Nation's Verdict | Every item has a hidden score out of 100. The icons score high. The forgettable stuff does not. |
| Form | Each game, every item gets a random swing of up to 15 points either way, so nobody can learn the answers. |
| The Sixpence | Like the coin in the Christmas pudding, one item in every category secretly hides a sixpence worth +40. |
| Thrift | Every quid you didn't spend is worth 1 point. Overpaying costs you. |
| Santa's Verdict | The Elf on the Shelf judges every set of five as a combination and gives 5 to 30 bonus points to the best one, with reasons. |

The highest total wins the category. If players tie, they share it. Whoever wins the most categories is crowned **Christmas Number One**. If the top players are level on categories, total points decides it.

At the end you get the final standings and post-match stats: Biggest Splurge, Steal of the Day, Sixpence Hunter and the Scrooge Award for whoever left the most money on the table.

## Playing on a phone

The phone layout is built for passing one phone round:

- On the start screen, the category sections and the rules are folded away so there's less scrolling. Tap a section to open it. The **Picked** line shows what's in your game, and each section shows how many of its categories you've picked.
- A row of player chips at the top shows everyone's money and slots, with a **Go** badge on whoever's turn it is.
- The auction sits straight underneath, so you never have to scroll to find it.
- The bid controls stay docked to the bottom of the screen while you scroll through the pool.
- Everyone's stockings are listed further down.

<p>
<img src="screenshots/mobile-pick.png" alt="Nominating an item on a phone" width="300">
<img src="screenshots/mobile-bid.png" alt="Bidding on a phone" width="300">
</p>

## Saving and carrying on

The game saves itself in your browser as you play. If you press **Back** or close the tab, open the start screen on the same device and press **Carry on** in the Paused bar at the top. Starting a new game replaces the paused one. Saved games don't move between devices.

## Categories

44 categories, each with at least 40 items, so even a 4-player game leaves plenty in the pool.

**Christmas (19):** Christmas Films, Christmas Bangers, Stocking Fillers, Christmas Afters, Festive Tipples, Panto, Deck the Halls, Best Present Ever, Christmas Characters, Christmas Party Buffet, Christmas Telly, Christmas Eve, Secret Santa, Overheard at Christmas Dinner, The Decorations Box, New Year's Eve, Snow Day, Christmas Crimes, Christmas Dinner Guests.

**Wildcards (25):**

- **Food & Drink:** Chain Restaurants, Winter Warmers, Cocktails, Cheeses, World Food, Coffee Shop Order
- **Telly, Film & Music:** Saturday Telly, Sitcom Legends, Game Shows, Film Franchises, Floor Fillers, Cartoon Characters
- **Sport & Games:** Video Games, Sport on the Telly, World Cup Moments, Gym Life
- **Everyday Life:** The Group Chat, Phones, School Trips, Office Life, The Airport, The Flat Share
- **Just for Fun:** Superpowers, Dream Jobs, Animal Kingdom

## Changing the game

Everything lives in one file, `index.html`. There's no build step.

- To play offline, download `index.html` and open it in any browser.
- To add or edit a category, search `index.html` for `const CATS=[`. Each category has an `id`, a `group` (`xmas` or `wild`), a `sub` for wildcards (`food`, `screen`, `play`, `life` or `fun`), a `name`, a `tag` line and a list of `items`.
- List the items from most iconic to least. The order sets the hidden score: the first item scores 100 and the last scores 45.
- Give every category at least 40 items, so a 4-player game (20 picks) still has choice at the end.

- Online play uses a Firebase Realtime Database. Its connection details are in the `window.BBO_FIREBASE` block near the top of `index.html`. They're designed to be public: access is controlled by the database's security rules, which only let signed-in players read and write individual rooms.
- Finished rooms stay in the database. They're tiny, but when nobody is playing you can clear them out in the Firebase console under **Realtime Database > Data** by deleting `rooms`.

Push your changes to `main` and GitHub Pages updates the live site within a minute or two.
