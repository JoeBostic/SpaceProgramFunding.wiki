# Space Program Funding Settings
<img align="right" src="/JoeBostic/SpaceProgramFunding/wiki/images/SettingsDialog.png"> This dialog lets you control the underlying constants and behavior of the mod. Before making changes, read the documentation carefully as there could be non-obvious side effects that you should be aware of.

## Settings Defaults
There are three buttons that let you load all settings from a respective configuration file. These are recommended settings for three kinds of playstyles.
* **Balanced**: Play like an easier Space Program that has a large commercial component to offset costs. The experience is somewhat halfway between normal KSP and 'Normal' settings. Contracts are not modified, maintenance costs are reduced, and reputation decay is reduced.
* **Normal**: This is the default way to play where funds primarily come from the Space Program funding and building reputation is the key. This is like NASA of old. It might even be a little bit easy, but that is the way I like to play so this is the default I normally use.
* **Hard**: Money is tighter and playing with careful attention to costs is important. This is like NASA of today.

### Funding Interval
Funds will be calculated and applied every 30 days by default. This allows you to change the number of days for each funding period. The days are calculated from the home system and is correct even if you have some mod that changes the home system rotation rate. 

> **Note:** 30 days is a long enough that most contracts within the Kerbin system can be completed in one Funding Period so no vessel maintenance costs are applied and short enough that minimal warping to next funding period is needed.

### Funding Multiplier times Rep
This is the constant that is multiplied by the Reputation Level to get the gross funding level. This is the direct way to make the game richer or poorer. 

> **Note:** As an example in late-game, you might have a reputation of 800 and a multiplier of 2200 which yields a gross budget of 1,760,000. This isn't as large as it seems since the Space Center and vessel maintenance takes a cut and you will likely be diverting some funds to reputation gain to combat reputation decay since quick-contracts become rarer in the late game.

### Minimum Reputation
When applying reputation penalties, the game will consider this reputation level as the minimum. This isn't a large amount, but does provide a backstop against reputation getting so low that the game enters a death-spiral. This should be large enough so that you can claw-back from a catastrophe even in the late-game. 150 is pretty good.

> **Note:** There is a portion of Kerbal-kind that is so gung-ho over the Kerbal Space Program that no matter what happens they will be loyal fans and ensure some minimum funding gets allocated.

### Contracts pay rep instead of funds?
Setting this to true means that funds rewards for most contracts are converted to reputation points (at a rate of 10,000 funds per reputation point). It is recommended that this be set to true, but if you want a more balanced game where contracts are also used to provide funds and reputation rises more slowly, then set it to false. 

> **Note:** Contracts that have already been offered are not affected by changing this toggle. Only contracts at the moment they are offered will look to this flag to see if they need modification to convert fund rewards to reputation.

### Funds per Reputation Point
This controls the conversion rate from funds to reputation points. Wherever funds are converted to reputation points, this is the conversion rate used.

> **Note:** In addition to affecting contract modification, it also applies when diverting net funds toward reputation gain.

### Fixed costs above budget or forgiven?
This, if true, means that non-discretionary spending that exceeds the funding level will not be extracted from the player's bank account, but rather just be forgiven. This feature only applies during some catastrophic condition where reputation is alarmingly low yet non-discretionary costs are high. For example, in the late game, you have a transport vessel that crashes and kills all Kerbals on board! This causes large reputation loss and could result in a condition where you would run out of funds necessary to recover your reputation up to a usable level and thus put the game into a death-spiral.

> **Note:** This setting defaults to false because there should be some real danger in letting your reputation get low. It makes the game more exciting when there are real consequences on the line.

### Decay Reputation each funding period?
This is the reputation decay that is applied each funding period. It will not decay below the minimum reputation level (see above). This decay is necessary to keep the Space Program Funding model from becoming overpowered due to reputation only moving upward.

> **Note:** Reputation decay in Kerbal Space Program can be harsh at high levels. For example, if your reputation level is 800 and you take a 10 point reputation hit, it actually lowers your reputation by 18 points. If you were get a 10 point reputation gain it actually only adds 2 points! The effect of this is that reputation decay at low levels isn't very harmful, but at higher levels can be very harsh.

### Reputation Decay per period
This slider controls how many (nominal) reputation points are lost every funding period. They way reputation works in Kerbal Space Program, the effect is more dramatic the higher the reputation level is. At a reputation level of 800, a 10 point loss really turns out to be about 18 points. At a reputation level of 100, a 10 point loss works out to 11 point loss.

> **Note:** Small values go a long way. 5 point loss is pretty reasonable, but going much larger can result in a heavy burden of trying to keep reputation level up in the late game where contracts take much longer to complete and reputation hits have a greater effect.

### Enable Kerbal wages (per Kerbal per XP level)?
This toggle enables giving a wage to your Kerbal astronauts. Each Kerbal is paid a wage that is based on whether the Kerbal is on assignment or not and multiplied by their XP level (+1). More experienced Kerbals get paid more. Wages are a non-discretionary expense and are deducted from the gross funding first.

> **Note:** This normally should be toggled on as wages are a large expense of any Space Agency.

### Assigned Kerbal Wage
This is the wage given to each Kerbal astronaut for each XP level (+1), but only for Kerbals that are assigned. These are Kerbals that are not sitting around the Astronaut Complex. A Kerbal at zero XP level has a multiplier of 1. A Kerbal at XP level 5 has a multiplier of 6.

> **Note:** This is "hazard pay" wage level and should always be higher than unassigned Kerbal wage rate.

### Unassigned Kerbal Wage
This is the wage given to each Kerbal astronaut that is sitting around the Astronaut Complex. The wage value is multiplied by the Kerbal's XP level (+1). This wage should be significantly less than the Assigned Kerbal Wage.

> **Note:** This value should be lower than Assigned Kerbal Wage, but not too low since having an excessive amount of idle astronauts should be discouraged. No Space Program likes a lot of idle employees.

### Enable Kerbal death penalty (Rep per XP level)?
This toggle makes it so that when a Kerbal dies or goes MIA there will be a reputation hit. The amount of reputation points lost is a multiple of this value and the XP level of the astronaut. For example, at value of 15 and a level 5 astronaut will result in a reputation loss of 90! If your reputation level was 800 at the time, then the actual reputation loss would be 162 due to the way Kerbal Space Program handles reputation adjustments.

> **Note:** You generally want this toggle to be on as loss of Kerbals should be a big deal.

### Reputation Penalty (for Kerbal death)
This specifies how many nominal reputation points are lost when a Kerbal dies or goes MIA. Higher values represent how much the Kerbal Space Program is concerned about Kerbal life. The way KSP handles reputation changes causes the penalty to hit much harder when the current reputation is higher! Losing a Kerbal can cause a large loss of funding.

> **Note:** If modeling NASA the value would be high, like 10-15. If modelling Soviet space agency, then a value of 0-5 would be more appropriate.

### Is Big-Project savings account allowed?
This flag controls if diverting funds into a big-project account (think of it like a savings-account) is allowed. Normally, you want this to be true unless you are using this mod as an augment to normal gameplay and want funds to still mostly come from contracts. In that case, this mod serves as a back-stop to running out of funds, but is not the primary driver of big-project funding.

### Big-Project multiple
The Big-Project reserve account is capped at a multiple of the gross budget. The cap is determined by taking this value and dividing it into the current reputation. Thus if your reputation level is 800 and this value is 50, then the Big-Project fund can accumulate no larger than 28,160,000 (using default settings).

> **Note:** This number should probably not be any lower than 50, which is rather generous as it is. The guiding factor is if you have mods installed that add very expensive parts far down the tech-tree. The Big-Project multiple should be set such that it can even be possible to unlock or build a vessel that uses those parts.

### Big-Project Fund Transfer Fee
This is the fee (taken as a percentage cut) for any funds that are transferred to the Big-Project account. There is no fee to withdraw funds from that account.

> **Note:** This percentage should be large. The penalty for using the Big-Project fund needs to be high enough to discourage just keeping the Big-Project diversion percent at maximum and thus undercut the very purpose of this mod. The money that flows in is "free" anyway, so a large processing fee shouldn't be an issue.

### Is diverting funds to create science points allowed?
For a more pure gameplay experience, you might want to turn this option, to convert funds into science points, off. Generally, science is extra plentiful in the stock game as it is.

### Is deverting funds to increase reputation allowed?
This controls whether the option to convert funds into reputation points is allowed. It is recommended to keep this turned on to represent funding that naturally goes toward public-relations as in a real space program. In the early game, this is not as useful, but in the late game where you are time-warping for transfer windows and interplanetary travel, it becomes useful to use this feature to prop up your reputation level.

### R&D cost per science point
This is the conversion rate for when funds are diverted to making science points.

> **Note:** This value is high enough that it doesn't make sense to create science points in the early game. In the late game, when funds are more plentiful, such diversion to science point gain could make sense.

### Structure Maintenance Costs
If this toggle is on, then there is an ongoing maintenance cost for the Kerbal Space Center. This represents the increased staff and equipment that upgraded facilities have. The cost depends on the structure and the upgrade level of that structure. 

The cost is calculated by taking the specified base cost and multiplying it by a factor based on the upgrade level. Upgrade level 1 (at game start), the factor is 0. At upgrade level 2, the factor is 2. At upgrade level 3, the factor is 4. For example, the Tracking Station with a cost of 3,000 would have a maintenance cost of 12,000 if upgraded to level 3. The Runway and the Launch-Pad have no maintenance cost!

> **Note:** The main purpose of these costs is to keep pressure on maintaining a good reputation level as the game moves into mid and late-game stages.

### Launch Costs (per launch per level per 100t)?
This toggles the launch costs which is a one-time cost (paid at the next funding period) when a vessel is launched. It represents the repair work need to cleanup/repair after a launch. The presumption is that large vessels (factors of 100 tons wet mass) cause more cleanup/repair work and the work is more costly when the launch facility has been upgraded. Level 1 facility has a multiplier of 0. A level 2 facility has a multiplier of 2. A level 3 facility has a multiplier of 4. 

> **Note:** The Runway typically has a cost value of zero since space-planes don't do any significant damage when taking off. Level 1 launch facilities are just fancy pieces of dirt and incur no launch costs.

### Enable monthly maintenance costs for vessels (per 100t)?
This factors in the costs that active mission have while the mission is active. This covers the staff, equipment, and office space that the Space Center bears. The cost is based as a value multiplied by the weight (per 100 tons) of the vessel. Big vessels require more maintenance than small vessels.

> **Note:** A Space Program that has many active missions that have outlived their usefulness is inefficient. The game performance improves as well if these obsolete vessels are discarded. Win. Win.

