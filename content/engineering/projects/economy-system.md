---
title: "Economy System"
---

[“imagine if you added gambling” - Amber 2026](https://discord.com/channels/772576325897945119/809620300727320596/1584040452410052680)
“lootboxes csgo skins trading system kalshi ai ads gambling alcohol drugs nightclub” - [Gabriel 2026](https://discord.com/channels/772576325897945119/809620242451660831/1584046646306803854)
“What is going on in here I leave for dinner and come back and we’re gambling and getting Jane street investment” - [Kian 2026](https://discord.com/channels/772576325897945119/809620300727320596/1584045116237156423)
### project goals
> Like we want to incentivize people doing projects and making progress ([Kian](https://discord.com/channels/772576325897945119/809620300727320596/1584065741274087465))
> serious talk tho i don't think we should punish people for not doing things, we should only incentivize people to do things ([CodeMyName](https://discord.com/channels/772576325897945119/809620242451660831/1584053064845762733))
### working items
- **terms**
	- raycoins - the primary unit of currency.
		- currently debated alternatives: bytecoins, hack coins, hack credits, codemycoins
		- regardless of our final decision, the currency will internally be called raycoins (lol)
- Amber will be working on the UI/UX for the website (<span color="red">decide domain</span>)
### proposed (up for debate)
- initial amount of raycoins distributed to everyone who participates in Commit Overflow (<span color="orange">discouraged, main sources of raycoins should be CHECKPOINTS and SHIPS, we should preserve and encourage that culture</span>)
	- definitely won’t get this ready by this commit overflow, but can apply a 2x multiplier / reward to people participating in 2026 commit overflow, and have a more fully fledged reward system in future years
- someone should make the service i should not name ranked but it's randomly matching up two people who have to pitch their yc B2B SaaS in one minute and whoever does it better gets positive elo → could do this once every hack night as a joke lol, or maybe have that open as a replacement to lunar landers every 10 mins or so (`larpmate.purduehackers.com`)
- to build the starboard system, the bot will initially have to scrape all past (public) messages in the Purdue Hackers server, and fetch reaction information. then, this can be committed to a database and updated with message edits/deletions/reacts as Discord events come in. this information can be used to train a neural network for what message content. <span color="orange">not yet sure if we want to tie this to the currency system (see </span><span color="orange">[here](https://discord.com/channels/772576325897945119/809620300727320596/1584040452410052680)</span><span color="orange"> and </span><span color="orange">[here](https://discord.com/channels/772576325897945119/809620300727320596/1584065324133916763)</span><span color="orange">)</span>
---
---
---
### kalshi clone (rayshi) {toggle="true"}
	<empty-block/>
---
# gambling
### <span discussion-urls="discussion://43c181f3-b6ed-800c-85dd-f010ed31e5f3/43c181f3-b6ed-8002-90a2-c71037f8fb9c/43c181f3-b6ed-80ce-9700-001c5b30beb9">`rayshi.purduehackers.com`</span> {toggle="true"}
	- This will be the core economy handling system, to avoid the limitations of Discord animations. It should be, more or less, a direct satire of Kalshi and Polymarket (for the memez).
### gashapon slots {toggle="true"}
	- Using obtained raycoins, users can gamble in various minigames. The primary gambling minigame will be **slots **for gashapons.
		- Slots games will consist of an initial bet, default 100 raycoins, else you cannot gamble. You also cannot gamble if you are in debt.
	- This will take inspiration from Dank Memer’s slots system, with custom assets for the slot machine rolls and resulting gashapons.
		- Gashapons will have different styling based on the type of reward and its rarity. You can gamble for any tier of decorations or aesthetic items (<span color="red">to be determined what these are</span>), but can also gamble for mythic/legendary rarity FREE items.
		- These free items can be used as a voucher for any action purchaseable using raycoins. For example, <span discussion-urls="discussion://43c181f3-b6ed-800c-85dd-f010ed31e5f3/43c181f3-b6ed-800f-b4a2-edf3c88bc970/43c181f3-b6ed-8098-ab1f-001ce0ddb621">+1 free song request at hack night, +1 free super chat on the hack night dashboard, etc.</span>
		- Other mythic/legendary items can include vouchers for custom keychains/badges (ex. sentry keychains)
		- There should also be certain incredibly rare gashapons of chromatic rarity, unlocking titles that are EXCLUSIVE to the gashapon and that cannot be bought directly. These will be of a “chromatic” rarity with rainbow styling; for example “Honorary Purdue Hackers President”
	- Users can also optionally gamble in poker games with other users in a separate `#rayshi` channel, or we could fork the Poker Night discord activity to make it more interactive. This would be disabled all times except “after hours” (1:30am - 5:30am Saturday, after Hack Night, this can be triggered when the Checkpoints website goes from presenting → “There are no more checkpoints”)