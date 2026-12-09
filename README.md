# Big Bid Off

A two-player auction draft game for Christmas. You both get the same pot of quid, take turns putting things up for auction, and outbid each other until you each have five picks. Then the game reveals whose five were actually best.

**Play it here: https://lewisjisaac.github.io/big-bid-off/**

No download and no sign-up. It works on a laptop, a tablet or a phone.

![The Big Bid Off auction screen](screenshots/game.png)

## What you need

- Two players, or two teams.
- One screen you can both see. Pass a phone between you, or put it on a laptop or the telly.
- Around 6 minutes per category.

## Setting up a game

1. Open the link.
2. Type in both names, or keep Team Red and Team Green.
3. Choose the pot per category: 50, 100, 150 or 200 quid. 100 is a good place to start. The pot resets for every category.
4. Pick your categories. Tap a card to turn it on or off, or use the quick buttons:
   - **Random 6 / 8 / 12** picks a random mix.
   - **All Christmas** or **All wildcards** picks a whole section.
   - **Shuffle the order** mixes up the running order.
5. Press **Start the auction**.

![The setup screen](screenshots/setup.png)

## How a category works

Each category is its own mini auction.

1. **Nominate.** Whoever's go it is picks anything from the pool and names an opening bid of at least 1 quid.
2. **Raise or pass.** The other player either bids higher or passes. Keep going back and forth.
3. **Sold.** When someone passes, the last bidder pays what they bid and the item goes in their stocking.
4. **Swap.** The other player nominates next.
5. **Five each.** The category closes when you both have five items.

You always have to keep 1 quid back for every empty slot, so you can't get stuck. The game shows each player the most they can bid.

Handy controls:

- **+1, +5, +10 and Max** change the bid quickly. You can also type a number and press Enter.
- **Undo** takes back the last move if someone tapped the wrong thing.
- **Sound on / Sound off** turns the gavel, sleigh bells and jingles on or off.

## How the winner is decided

When a category closes, every item is revealed with its score.

| Scoring | How it works |
| --- | --- |
| The Nation's Verdict | Every item has a hidden score out of 100. The icons score high. The forgettable stuff does not. |
| Form | Each game, every item gets a random swing of up to 15 points either way, so nobody can learn the answers. |
| The Sixpence | Like the coin in the Christmas pudding, one item in every category secretly hides a sixpence worth +40. |
| Thrift | Every 5 quid you didn't spend is worth 1 point. Overpaying costs you. |
| Santa's Verdict | The Elf on the Shelf judges both sets of five as a combination and gives 5 to 30 bonus points to the better set, with reasons. |

The highest total wins the category. Whoever wins the most categories is crowned **Christmas Number One**. If you're level on categories, total points decides it.

At the end you also get post-match stats: Biggest Splurge, Steal of the Day, Sixpence Hunter and the Scrooge Award for whoever left the most money on the table.

## Saving and carrying on

The game saves itself in your browser as you play. If you close the tab, open the link again on the same device and press **Carry on**. Saved games don't move between devices.

## On a phone

The layout stacks for smaller screens, so it's easy to pass one phone back and forth.

<img src="screenshots/mobile.png" alt="Big Bid Off on a phone" width="320">

## Categories

44 categories, each with 30 or more items.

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
- Every category needs at least 10 items, and 30 or more plays best.

Push your changes to `main` and GitHub Pages updates the live site within a minute or two.
