<p align="center"><img src="docs/logo.png" width="128" alt="John Dezzer's Adventurer Assistant"></p>

# John Dezzer's Adventurer Assistant

## Install these too

- **[Questie](https://www.curseforge.com/wow/addons/questie/download)** and **[QuestieDB](https://www.curseforge.com/wow/addons/questiedb/files/all?page=1&pageSize=20&gameVersionTypeId=88568&showAlphaFiles=hide)** (the top file, marked Forever): the quests, zones, map clicks and mob tooltips come from their data. Without them only the XP bar works.
- **[Auctionator](https://www.curseforge.com/wow/addons/auctionator)**: the auction prices and the market moves.

## What it's for

A helper for levelling on **WoW Forever**. Questie shows you where quests are. It doesn't tell you which zone to go to at your level, what a quest is about before you walk there, how much XP is sitting in your log, or that the quest you just took leads to a dungeon. And between quests your bags fill up with things you can't price at a glance. Adventurer Assistant answers those questions on the screens you already use: the minimap, the world map, the XP bar, the quest tracker, tooltips, your bags and the auction house.

A short tour opens on the first login. Every part can be switched off.

## How it helps

### Where to quest next

**The problem:** you ding, your zone runs dry, and you don't know where to go. You fly somewhere and find you've already done most of it, or that the quests there are for a group.

**How it's solved:** the scroll button by the minimap opens *Quests for you*: zones and dungeons with quests for your level, lowest first, with the level range, how many quests and how many are already in your log.

- **A zone's quest list.** Hover a zone to peek at its quests, click it to open them beside the list.
- **Elite and dungeon signs.** A skull marks a group quest; an eye marks a dungeon quest, or a chain that leads to one. You know you'll need a group before you start, not at the last step.
- **Quest chains.** Hover a quest and its whole chain opens beside the list, step by step, with the ones you've done in green and the dungeon it leads to on top.
- **Level range.** The cogwheel sets how far below and above your level the window looks. Questie's own level settings are left alone.
- **Hide a zone.** Untick a zone you don't want to see and it moves down to Hidden zones.

### What a quest is, before you take it

**The problem:** a "!" on the map tells you a quest is there, not what it asks or what it pays.

**How it's solved:** click a quest in the lists, or click a Questie icon on the world map or minimap, and its page opens with the objectives, what the giver says, the rewards and a Wowhead link already selected (Ctrl+C, then paste it in your browser). The quest log gets a Wowhead button next to the title too.

### How much XP is waiting

**The problem:** you can't tell how close your next level is once the quests in your log are handed in, or which of them are worth finishing.

- **XP bar.** Drawn over the game's own: this level's XP, the part from kills, the quests ready to hand in, the tracked quests not done yet, and rested XP, each in its own colour. Hover it for XP by level, by zone and all time.
- **Quest tracker.** Each quest's XP in a column of its own, with Ready and In progress totals at the bottom. Unfinished quests come first, lowest level on top; ready ones go below a green line, dimmed.
- **Mob tooltips.** Hover a mob your quest needs: how many you've killed and how many are left, with the XP of each.

### Getting to a spot

**The problem:** a guide or a player in chat says "the cave is at 57, 55", and the game has no way to mark that.

**How it's solved:** type `/way 57 55`. A star appears on the map and the minimap, and an arrow points you there with the distance. Right-click a star to remove it; `/way clear` removes them all.

### What your things are worth

**The problem:** the game only shows a vendor price, and only when you hover an item one at a time. Loot lands in whatever slot is free.

- **A price under every slot.** What the stack sells for at a vendor (the auction price from Auctionator when a vendor won't buy it), and the total at the bottom of the bag, with what [Scrap](https://www.curseforge.com/wow/addons/scrap) will sell.
- **Sorted bags.** Gear, Use, Crafting, Recipes, Other, Quest, Scrap, the most valuable stack first. Sorting can be turned off and the prices stay.
- **The bank from anywhere.** Bank and Guild bank tabs on the bag show what was there on your last visit; All shows bag, bank and guild bank together.

### Selling on the auction house

**The problem:** the game's Sell tab puts in a price from the cheapest auction, even when that's one player dumping far under everyone else, and for gear it mixes every suffix and item level together.

**How it's solved:** in the game's own Sell tab, your exact item's auctions come first, and a panel beside the window shows how many are on sale, the lowest price and the median, with dumps in red. Min and Median buttons put in a price one copper under either. Every look is kept and drawn as a price history chart.

### Which prices are moving

**The problem:** an Auctionator scan is one day's snapshot. You can't see that ore has gone up 40% in a week while fewer people sell it.

**How it's solved:** after a scan, one chat line says how many items rose and fell, and `/market` lists them. Items that moved get an arrow on their bag slot and a line in their tooltip, like "Demand rising: price +40%, supply -35% in 9 days".

### Sending mail to an alt

**The problem:** sending a stack of ore to an alt means dragging stacks into the letter one by one.

**How it's solved:** with the mailbox open, **Ctrl-click** an item in your bags and it goes into the first free slot of the letter. **Max** adds every other stack of the items already attached, until the slots are full.

### Your damage

**The problem:** Forever doesn't let addons read the combat log, so the usual damage meters don't work.

**How it's solved:** a small table of your damage and your pet's, each spell with its share, for the last fight and all time. It's off at first: turn it on in the options.

## Install

1. Download **[JohnDezzerAdventurerAssistant.zip](https://github.com/johndezzer/JohnDezzerAdventurerAssistant/releases/latest/download/JohnDezzerAdventurerAssistant.zip)** and unpack it into `World of Warcraft\_forever_\Interface\AddOns`.
2. Install the addons listed at the top the same way.

On the first login a short tour shows every part. Run it again any time: Esc → Options → AddOns → John Dezzer's Adventurer Assistant → **Show intro again**.

## The tour, step by step

### 1. Welcome

![Welcome](docs/tour/01-welcome.jpg)

What the guide does: where your quests are, how much XP they give, how much is left to do.

### 2. XP bar

![XP bar](docs/tour/02-xp-bar.jpg)

Your XP at a glance, drawn over the game's XP bar:

- Purple: this level's XP.
- Orange: the part from kills.
- Green: ready quests, the XP you get when you hand them in.
- Yellow: tracked quests not done yet.
- Blue: rested bonus.

Hover: XP from mobs and quests for this level, this zone and all time. Right-click: this table. Click: every zone and level you got XP in.

### 3. Quests for you: the button

![Minimap button](docs/tour/03-minimap-button.jpg)

The scroll button by the minimap opens **Quests for you**: zones and dungeons with quests for your level.

### 4. Quests for you: the list

![Quests for you](docs/tour/04-quests-for-you.jpg)

- **Zones** and **Dungeons** tabs at the top; zones and dungeons, lowest level first; your current zone in green.
- Each row: level range, number of quests, how many are already in your log. In the Zones tab also how many of them are elite (skull column) and how many have the eye, in a dungeon or leading to one (eye column).
- Colours: green easy, yellow your level, orange hard, red very hard.
- Hover a zone: its quests in a small table beside the window, the ones in your log on a yellow band.
- Right-click a zone: open it on the world map.
- Untick a row: it moves down to **Hidden zones**. Questie is not affected.
- Capital cities are not listed; their quests go to the zone they send you to.

### 5. A zone's quests

![A zone's quests](docs/tour/05-a-zones-quests.jpg)

Click a zone: its quests open beside the list. "in log" means you already have that quest.

- A **skull** before a quest: an elite (group) quest.
- A small **eye** (the dungeon finder's) before a quest: a dungeon quest, or a quest whose chain leads to a dungeon quest further on.
- A dungeon's list has no signs: its quests are all dungeon quests.
- Hover a quest that is part of a chain: the chain opens beside the list (next step).

### 6. Quest chains

![Quest chains](docs/tour/06-quest-chains.jpg)

Hover a quest that is part of a chain: every step of the chain opens beside the list, numbered.

- The quest you pointed at on a yellow band, quests you have done on a green band (as on the quest tracker), "in log" for the ones you have.
- The skull and the eye as in the list.
- On top: the dungeon the chain leads to ("Leads to …"), or "Dungeon quest: …" for a dungeon quest itself.
- The panel stays while the mouse is on the quest or on the panel. Click a quest in it: its page.

### 7. Quest page

![Quest page](docs/tour/07-quest-page.jpg)

Click a quest: its page with objectives, description, rewards and a Wowhead link (Ctrl+C to copy).

### 8. Level range

![Level range](docs/tour/08-level-range.jpg)

The cogwheel opens this box:

- **Levels below**: how far under your level to look.
- **Levels above**: how far over it.
- **Show hidden quests**: bring back quests you hid in Questie.

Only this window uses the range; Questie's level settings don't change it.

### 9. Quests on the map

![Quests on the map](docs/tour/09-quests-on-the-map.jpg)

Click a quest icon on the world map or the minimap, even for a quest you haven't taken: its page opens with objectives, rewards and a Wowhead link. Ctrl-click works everywhere. The quest log also gets a Wowhead button next to the quest title.

### 10. Quest tracker

![Quest tracker](docs/tour/10-quest-tracker.jpg)

- XP of every tracked quest, in a column of its own: green when ready to hand in, yellow when not.
- Before the XP, the same signs as in a zone's quest list: the **skull** for an elite quest, the **eye** for a dungeon quest or a chain that leads to one.
- Totals at the bottom: Ready and In progress.
- Order: unfinished quests first, lowest level on top; ready quests below the green line, dimmed.
- A quest with no objectives ("talk to", "deliver") counts as not done until handed in.
- Drag the grip in the corner to change the tracker's height.

### 11. Mob tooltips

![Mob tooltips](docs/tour/11-mob-tooltips.jpg)

Hover a mob your quest needs:

- **Killed**: kills for this quest so far, and their XP.
- **Left**: kills still needed, and the XP they'll bring.
- Drop chance from your own kills instead of the database figure, once you have killed the mob for the quest.

### 12. /way

![way](docs/tour/12-way.jpg)

A guide or chat says "the cave is at 57, 55"?

1. Type `/way 57 55` (a note after the numbers is optional).
2. A star appears on the map and minimap.
3. An arrow leads you there, with the distance.

Right-click a star to remove it, `/way clear` removes all. The arrow also follows the pin you set on the game's map. The star goes away once you reach it; marks last until logout.

### 13. Bags

![Bags](docs/tour/13-bags.jpg)

- Under every slot: what the stack sells for at a vendor.
- The bottom line: the total, and what Scrap will sell.
- The items in sections, most valuable first: Gear, Use, Crafting, Recipes, Other, Quest, Scrap. Sorting can be turned off in the settings; the prices stay.

### 14. Mail

![Mail](docs/tour/14-mail.jpg)

Sending cloth or ore to an alt means dragging stacks into the letter one by one, slot after slot. Two shortcuts on the Send Mail tab:

- **Ctrl + left-click** an item in your bags: it goes straight into the first free slot of the letter. No dragging. If the Inbox tab is open, it switches to Send Mail.
- **Max** (under the attachments, next to "Send Money"): put one stack in, press Max, and every other stack of the same item follows until the slots are full. Bound items are skipped.

### 15. Settings

![Settings](docs/tour/15-settings.jpg)

Esc → Options → AddOns → John Dezzer's Adventurer Assistant:

- At the top: the addons this one needs (Questie, QuestieDB), and whether each is installed and on.
- A card for each part, with a picture of it in the game: click the card to turn it on or off. Hover it for what it does. The **Damage table** (you and your pet) is off by default.
- **Show intro again**: this tour.

## Bugs

Addon errors are printed in chat, so nothing fails silently. Found a bug? [Open an issue](https://github.com/johndezzer/JohnDezzerAdventurerAssistant/issues).

## License

[MIT](LICENSE). Quest texts belong to Blizzard Entertainment.

## Thanks

- The [Questie](https://www.curseforge.com/wow/addons/questie) team (Aero, Logon, Muehe, TheCrux (BreakBB), Drejjmit, Dyaxler, Cheeq, TechnoHunter, Yttrium and everyone else): quest, mob and XP data come from Questie at run time.
- [QuestieDB](https://www.curseforge.com/wow/addons/questiedb), code by Logonz: the quest database for Forever.
- [Auctionator](https://www.curseforge.com/wow/addons/auctionator) by plusmouse and Borjamacare: the auction prices and the price history the market moves are made from.
- Quest descriptions are Blizzard's own quest texts, collected with the help of the Spoken addon.
