# Space Program Funding Settings
<img align="right" src="/JoeBostic/SpaceProgramFunding/wiki/images/SettingsDialog.png"> This dialog lets you control the underlying constants and behavior of the mod. Access this dialog from the Settings popup either when starting a new game or from the pause menu (<esc> key). Before making changes, read the documentation carefully as there could be non-obvious side effects that you should be aware of.

## Settings Defaults
There are four difficulty presets that initialize the settings from a configuration file. These are recommended settings, but can be changed on an individual basis as desired.
* **Easy**: Play like an easier Space Program that has a large commercial component to offset costs. The experience is somewhat halfway between normal KSP and 'Normal' settings. Contracts are not modified, maintenance costs are reduced, and reputation decay is reduced.
* **Normal**: This is the default way to play where funds primarily come from the Space Program funding and building reputation is the key. This is like NASA of old. It might even be a little bit easy, but that is the way I like to play so this is the default I normally use.
* **Moderate**: Half-way between Normal and Hard.
* **Hard**: Money is tighter and playing with careful attention to costs is important. This is like NASA of today.

## Funding & Reputation

### Funding Interval (days)
Funds will be calculated and applied every 30 days by default. This allows you to change the number of days for each funding period. The days are calculated from the home system and is correct even if you have some mod that changes the home system rotation rate. 

> **Note:** 30 days is a long enough that most contracts within the Kerbin system can be completed in one Funding Period so no vessel maintenance costs are applied and short enough that minimal warping to next funding period is needed.

### Funds per Preputation point warded
This is the constant that is multiplied by the Reputation Level to get the gross funding level. This is the direct way to make the game richer or poorer. 

> **Note:** As an example in late-game, you might have a reputation of 800 and a multiplier of 2200 which yields a gross budget of 1,760,000. This isn't as large as it seems since the Space Center and vessel maintenance takes a cut and you will likely be diverting some funds to reputation gain to combat reputation decay since quick-contracts become rarer in the late game.

### Contracts pay rep instead of funds?
Setting this to true means that funds rewards for most contracts are converted to reputation points (at a rate of 10,000 funds per reputation point). It is recommended that this be set to true, but if you want a more balanced game where contracts are also used to provide funds and reputation rises more slowly, then set it to false. 

> **Note:** Contracts that have already been offered are not affected by changing this toggle. Only contracts at the moment they are offered will look to this flag to see if they need modification to convert fund rewards to reputation.

### Excess costs covered
This, if true, means that non-discretionary spending that exceeds the funding level will not be extracted from the player's bank account, but rather just be forgiven. This feature only applies during some catastrophic condition where reputation is alarmingly low yet non-discretionary costs are high. For example, in the late game, you have a transport vessel that crashes and kills all Kerbals on board! This causes large reputation loss and could result in a condition where you would run out of funds necessary to recover your reputation up to a usable level and thus put the game into a death-spiral.

> **Note:** This setting defaults to false because there should be some real danger in letting your reputation get low. It makes the game more exciting when there are real consequences on the line.

### Rep Decay Rate
This is the reputation decay that is applied each funding period. It will not decay below the minimum reputation level (see below). This decay is necessary to keep the Space Program Funding model from becoming overpowered due to reputation only moving upward.

> **Note:** Reputation decay in Kerbal Space Program can be harsh at high levels. For example, if your reputation level is 800 and you take a 10 point reputation hit, it actually lowers your reputation by 18 points. If you were get a 10 point reputation gain it actually only adds 2 points! The effect of this is that reputation decay at low levels isn't very harmful, but at higher levels can be very harsh.

### Minimum Rep
When applying reputation penalties, the game will consider this reputation level as the minimum. This isn't a large amount, but does provide a backstop against reputation getting so low that the game enters a death-spiral. This should be large enough so that you can claw-back from a catastrophe even in the late-game. 150 is pretty good.

> **Note:** There is a portion of Kerbal-kind that is so gung-ho over the Kerbal Space Program that no matter what happens they will be loyal fans and ensure some minimum funding gets allocated.

### Kerba Death Penalty
This specifies how many nominal reputation points are lost when a Kerbal dies or goes MIA. Higher values represent how much the Kerbal Space Program is concerned about Kerbal life. The way KSP handles reputation changes causes the penalty to hit much harder when the current reputation is higher! Losing a Kerbal can cause a large loss of funding.

> **Note:** If modeling NASA the value would be high, like 10-15. If modelling Soviet space agency, then a value of 0-5 would be more appropriate.

### Allow diverting funds to raise reputation
This controls whether the option to convert funds into reputation points is allowed. It is recommended to keep this turned on to represent funding that naturally goes toward public-relations as in a real space program. In the early game, this is not as useful, but in the late game where you are time-warping for transfer windows and interplanetary travel, it becomes useful to use this feature to prop up your reputation level.

### Funds per reputation
This controls the conversion rate from funds to reputation points. Wherever funds are converted to reputation points, this is the conversion rate used.

> **Note:** In addition to affecting contract modification, it also applies when diverting net funds toward reputation gain.

## Miscellaneous

### Launchpad Launch Cost
This toggles the launch costs which is a one-time cost (paid at the next funding period) when a vessel is launched from the launchpad. It represents the repair work need to cleanup/repair after a launch. The presumption is that large vessels (factors of 100 tons wet mass) cause more cleanup/repair work and the work is more costly when the launch facility has been upgraded. Level 1 facility has a multiplier of 0. A level 2 facility has a multiplier of 2. A level 3 facility has a multiplier of 4. Vessels under 100 tons incur no launch costs.

### Runway Launch Cost
This toggles the launch costs which is a one-time cost (paid at the next funding period) when a vessel is launched from the runway. It represents the repair work need to cleanup/repair after a launch. Vessels under 100 tons incur no launch costs regardless of this setting.

> **Note:** The Runway typically has a cost value of zero since space-planes don't do any significant damage when taking off. 

### Active vessel cost per 100 tons
This factors in the costs that active mission have while the mission is active. This covers the staff, equipment, and office space that the Space Center bears. The cost is based as a value multiplied by the weight (per 100 tons) of the vessel. Big vessels require more maintenance than small vessels.

> **Note:** A Space Program that has many active missions that have outlived their usefulness is inefficient. The game performance improves as well if these obsolete vessels are discarded. Win. Win.

### Assigned wage per XP level
This is the wage given to each Kerbal astronaut for each XP level (+1), but only for Kerbals that are assigned. These are Kerbals that are not sitting around the Astronaut Complex. A Kerbal at zero XP level has a multiplier of 1. A Kerbal at XP level 5 has a multiplier of 6.

> **Note:** This is "hazard pay" wage level and should always be higher than unassigned Kerbal wage rate.

### Unassigned wage per XP level
This is the wage given to each Kerbal astronaut that is sitting around the Astronaut Complex. The wage value is multiplied by the Kerbal's XP level (+1). This wage should be significantly less than the Assigned Kerbal Wage.

> **Note:** This value should be lower than Assigned Kerbal Wage, but not too low since having an excessive amount of idle astronauts should be discouraged. No Space Program likes a lot of idle employees.

### Big-Project multiple
The Big-Project reserve account is capped at a multiple of the current gross budget. The higher your reputation, the more funds can be saved in the savings account.

> **Note:** This number should probably not be high since, ideally, funds should not become excessive through long time-warps.

### Big-Project Fee
This is the fee (taken as a percentage cut) for any funds that are transferred to the Big-Project account. There is no fee to withdraw funds from that account.

> **Note:** This percentage should be large. The penalty for using the Big-Project fund needs to be high enough to discourage just keeping the Big-Project diversion percent at maximum and thus undercut the very purpose of this mod. The money that flows in is "free" anyway, so a large processing fee shouldn't be an issue.

### Allow diverting fund to create science points
For a more pure gameplay experience, you might want to turn this option, to convert funds into science points, off. Generally, science is extra plentiful in the stock game as it is.

### Funds per science point
This is the conversion rate for when funds are diverted to making science points.

> **Note:** This value is high enough that it doesn't make sense to create science points in the early game. In the late game, when funds are more plentiful, such diversion to science point gain could make sense.

## Facilities

### Facility costs enabled
If this toggle is on, then there is an ongoing maintenance cost for the Kerbal Space Center. This represents the increased staff and equipment that upgraded facilities have. The cost depends on the structure and the upgrade level of that structure. 

The cost is calculated by taking the specified base cost and multiplying it by a factor based on the upgrade level of that structure. Upgrade level 1 (at game start), the factor is 0. At upgrade level 2, the factor is 2. At upgrade level 3, the factor is 4. For example, the Tracking Station with a cost of 3,000 would have a maintenance cost of 12,000 if upgraded to level 3. The Runway and the Launch-Pad have no maintenance cost regardless of upgrade level!

> **Note:** The main purpose of these costs is to keep pressure on maintaining a good reputation level as the game moves into mid and late-game stages.



