---
title: "Economy System"
---

[“imagine if you added gambling” - Amber 2026](https://discord.com/channels/772576325897945119/809620300727320596/1584040452410052680)
“lootboxes csgo skins trading system kalshi ai ads gambling alcohol drugs nightclub” - [Gabriel 2026](https://discord.com/channels/772576325897945119/809620242451660831/1584046646306803854)
“What is going on in here I leave for dinner and come back and we’re gambling and getting Jane street investment” - [Kian 2026](https://discord.com/channels/772576325897945119/809620300727320596/1584045116237156423)
“lootboxes csgo skins trading system kalshi ai ads gambling alcohol drugs nightclub” - [Gabriel 2026](https://discord.com/channels/772576325897945119/809620242451660831/1584046646306803854)
### project goals
> Like we want to incentivize people doing projects and making progress ([Kian](https://discord.com/channels/772576325897945119/809620300727320596/1584065741274087465))
> serious talk tho i don't think we should punish people for not doing things, we should only incentivize people to do things ([CodeMyName](https://discord.com/channels/772576325897945119/809620242451660831/1584053064845762733))
### prior art / inspiration
- [Handmade Network](https://handmade.network/): has a similar #checkpoints system, you can tag posts to automatically update a blog page per user, per project ([as per rahul](https://discord.com/channels/772576325897945119/809620242451660831/1584046608620982305))
### working items
- **terms**
	- raycoins - the primary unit of currency.
		- currently debated alternatives: bytecoins, hack coins, hack credits, codemycoins
		- regardless of our final decision, the currency will internally be called raycoins (lol)
	- Central Rayserve Bank - the central bank that mints new raycoins, sets interest rates for loans, and manages the <span color="red">checkpoints stock market </span>
- Amber will be working on the UI/UX for the website (<span color="red">decide domain</span>)
### proposed (up for debate)
- Ray is Peter Thiel and Gabriel is Satoshi Nakamoto (thi
- initial amount of raycoins distributed to everyone who participates in Commit Overflow (<span color="orange">discouraged, main sources of raycoins should be CHECKPOINTS and SHIPS, we should preserve and encourage that culture</span>)
	- definitely won’t get this ready by this commit overflow, but can apply a 2x multiplier / reward to people participating in 2026 commit overflow, and have a more fully fledged reward system in future years
- someone should make the service i should not name ranked but it's randomly matching up two people who have to pitch their yc B2B SaaS in one minute and whoever does it better gets positive elo → could do this once every hack night as a joke lol, or maybe have that open as a replacement to lunar landers every 10 mins or so (`larpmate.purduehackers.com`)
- to build the starboard system, the bot will initially have to scrape all past (public) messages in the Purdue Hackers server, and fetch reaction information. then, this can be committed to a database and updated with message edits/deletions/reacts as Discord events come in. this information can be used to train a neural network for what message content. <span color="orange">not yet sure if we want to tie this to the currency system (see </span><span color="orange">[here](https://discord.com/channels/772576325897945119/809620300727320596/1584040452410052680)</span><span color="orange"> and </span><span color="orange">[here](https://discord.com/channels/772576325897945119/809620300727320596/1584065324133916763)</span><span color="orange">)</span>
- consider having gashapon rolling be like the CS:GO lootbox rolling animation 😭
---
---
---
### [kalshi clone](https://discord.com/channels/772576325897945119/809620242451660831/1584045289894056160) (rayshi) → <span color="red">do not implement for now, not relevant to the raycoins goal</span> {toggle="true"}
	`kalshi.purduehackers.com`
	- Functioning as a parody of Kalshi/Polymarket, this will be a fake prediction market where organizers add fantastical premises (”bet 100 raycoins on how big the curve will be in ma162”, “how many times will ved be drawn by people at next hack night”) related to Purdue, and Purdue Hackers can bet raycoins on these prediction market events. Similar to Kalshi and Polymarket, there is no “house”, but the Central Rayserve Bank (led by Kian) takes a cut of all transactions. This means that the losers’ investments directly funds the winners, and they get back their initial investments. (<span color="blue">This is obviously all just a joke, no actual predictions will be made on current events</span>).
		> An option is to make fixed scenarios, i.e. organizers create a scenario for you to bet on. Like we set "how many times will Ved be drawn" and you can make your bets. Or you wager some amount and winner takes all \[instead of betting against the house\]. That way you don't have money coming from thin air. \[[Kian](https://discord.com/channels/772576325897945119/809620242451660831/1584047829985267753), #design\]
	- [**If organizers are caught performing insider trading, they spend 100 years in ray jail (can’t use any raycoins).**](https://discord.com/channels/772576325897945119/809620242451660831/1584047447674462301)
### checkpoints stock market {toggle="true"}
	- <span color="blue">**This is the main source of raycoins**</span>, and the main purpose for this entire economy system existing. Under this system, every checkpoint in #checkpoints can conceptually be thought of as a “stock” (a project). A project starts on a user’s first checkpoint (NEVER a #ship, all stocks can only start from a #checkpoint to encourage process logging). This stock <span color="red">can issue shares….</span> Other Purdue Hackers can then “invest” and hype up said projects by *investing* in these checkpoints with an arbitrary amount of raycoins they choose. Then, if the #checkpoint becomes a #ship, the investor duly gets rewarded (how? what amount?). <span color="red">However, until the project hits a #ship, those raycoins are forever held in escrow, so the investors have a financial incentive for the project to ship.</span>
### Hack Night features {toggle="true"}
	**super chat**
	- Currently, the Hack Night dashboard already displays information such as the current time, the Hack Night version, and a scrolling list of Discord messages pulled directly from the server.
	- I propose a sort of “super chat” auction that runs every <span color="red">5-10 minutes</span>. During each ten-minute interval, a user can head to <span discussion-urls="discussion://43c181f3-b6ed-800c-85dd-f010ed31e5f3/43c181f3-b6ed-805b-83b5-c3df6ceddc15/43c181f3-b6ed-80c0-95bc-001cd627562b">`night.purduehackers.com`</span>, and users can bid raycoins to “win” the super chat auction. Alongside the bid, each user submits a custom message to display. While an auction is running, the highest bidder + bid amount will be clearly visible underneath the Hack Night version number as a subtitle, and can also be easily viewed from the bidding screen. Organizers can view all submitted messages, and can delete inappropriate ones, removing it from the auction and returning bidded raycoins to the user. Additionally, organizers can choose to timeout/ban that user from submitting additional super chats if they continue to abuse the feature. At the end of the ten minutes, the organizers can (<span color="red">optionally</span>) approve the super chat message, and then it will display over the Hack Night dashboard, <span color="red" discussion-urls="discussion://43c181f3-b6ed-800c-85dd-f010ed31e5f3/43c181f3-b6ed-805b-83b5-c3df6ceddc15/43c181f3-b6ed-80f6-857b-001c3b2b62b7">much like how #checkpoints and #ships display</span>.
	- <span color="red">We may also consider making reactions for checkpoints paid with raycoins, but this may unintentionally end up discouraging people from reacting, so I don’t like this idea; we should keep checkpoint reactions free.</span>
### `economy`<span discussion-urls="discussion://43c181f3-b6ed-800c-85dd-f010ed31e5f3/43c181f3-b6ed-8002-90a2-c71037f8fb9c/43c181f3-b6ed-80ce-9700-001c5b30beb9">`.purduehackers.com`</span> {toggle="true"}
	- This will be the core economy handling system, to avoid the limitations of Discord animations. It should be, more or less, a direct satire of Kalshi and Polymarket (for the memez). The homepage should be *inspired by* GTA6 as well (amber you got ts just don’t get us copyright striked).
---
# gambling
### gashapon slots {toggle="true"}
	- Using obtained raycoins, users can gamble in various minigames. The primary gambling minigame will be **slots **for gashapons.
		- Slots games will consist of an initial bet, default 100 raycoins, else you cannot gamble. You also cannot gamble if you are in debt.
	- This will take inspiration from Dank Memer’s slots system, with custom assets for the slot machine rolls and resulting gashapons.
		- Gashapons will have different styling based on the type of reward and its rarity. You can gamble for any tier of decorations or aesthetic items (<span color="red">to be determined what these are</span>), but can also gamble for mythic/legendary rarity FREE items.
		- These free items can be used as a voucher for any action purchaseable using raycoins. For example, <span discussion-urls="discussion://43c181f3-b6ed-800c-85dd-f010ed31e5f3/43c181f3-b6ed-800f-b4a2-edf3c88bc970/43c181f3-b6ed-8098-ab1f-001ce0ddb621">+1 free song request at hack night, +1 free super chat on the hack night dashboard, etc.</span>
		- Other mythic/legendary items can include vouchers for custom keychains/badges (ex. sentry keychains)
		- There should also be certain incredibly rare gashapons of chromatic rarity, unlocking titles that are EXCLUSIVE to the gashapon and that cannot be bought directly. These will be of a “chromatic” rarity with rainbow styling; for example “Honorary Purdue Hackers President”
	- Users can also optionally gamble in poker games with other users in a separate `#rayshi` channel, or we could fork the Poker Night discord activity to make it more interactive. This would be disabled all times except “after hours” (1:30am - 5:30am Saturday, after Hack Night, this can be triggered when the Checkpoints website goes from presenting → “There are no more checkpoints”)