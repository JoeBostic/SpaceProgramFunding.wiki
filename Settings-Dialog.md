# Space Program Funding Settings
This dialog lets you control the underlying constants and behavior of the mod. Before making changes, read the documentation carefully as there could be non-obvious side effects that you should be aware of.

### Funding Interval
Funds will be calculated and applied every 30 days by default. This allows you to change the number of days for each funding period. The days are calculated from the home system and is correct even if you have some mod that changes the home system rotation rate. 

> **Note:** 30 days is a long enough that most contracts within the Kerbin system can be completed in one Funding Period so no vessel maintenance costs are applied and short enough that minimal warping to next funding period is needed.

### Funding Multiplier times Rep
This is the constant that is multiplied by the Reputation Level to get the gross funding level. This is the direct way to make the game richer or poorer. 

> **Note:** An example of late-game might have a reputation of 800 and a multiplier of 2200 which yields a gross budget of 1,760,000. This isn't as large as it seems since the Space Center and vessel maintenance takes a cut and you will likely be diverting some funds to reputation gain to combat reputation decay since quick-contracts become rarer in the late game.

### Minimum Reputation
When calculating Gross funding and also when applying reputation penalties, the game will consider this reputation level as the minimum. This isn't a large amount, but does provide a backstop against reputation going negative and to keep the early game moving a little faster. To prevent a potential death-spiral, set this to about 100 to generate enough funds to cover typical non-discretionary spending in the late game, but this will turbo-charge the early game, so be careful.

> **Note:** There is a portion of Kerbal-kind that is so gung-ho over the Kerbal Space Program that no matter what happens they will be loyal fans and ensure some minimum funding gets allocated.

### Contracts pay rep instead of funds?
Setting this to true means that funds rewards for most contracts are converted to reputation points (at a rate of 10,000 funds per reputation point). It is recommended that this be set to true, but if you want a more balanced game where contracts are also used to provide funds and reputation rises more slowly, then set it to false. 

> **Note:** Contracts that have already been offered are not affected by changing this toggle. Only contracts at the moment they are offered will look to this flag to see if they need modification to convert fund rewards to reputation.

### Funds per Reputation Point
This controls the conversion rate from funds to reputation points. Wherever funds are converted to reputation points, this is the conversion rate used.

> **Note:** In addition to affecting contract modification, it also applies when diverting net funds toward reputation gain.

### Fixed costs above budget or forgiven?
This, if true, means that non-discretionary spending that exceeds the funding level will not be extracted from the player's bank account, but rather just be forgiven. This feature only applies during some catastrophic condition where reputation is alarmingly low yet non-discretionary costs are high. For example, in the late game, you have a transport vessel that crashes and kills all Kerbals on board! This could result in a condition where you would run out of funds necessary to recover your reputation up to a usable level and thus put the game into a death-spiral.

> **Note:** This setting defaults to false because there should be some real danger in letting your reputation get low. It makes the game more exciting when there are real consequences on the line.

### Stop Time-warp / Set KAC Alarm on funding period?
This will cause an alarm clock event to be added to Kerbal Alarm Clock (if it is installed) for each budget period. 

> **Note:** In the early game you will want to this to be true as missions are greatly affected by the funding interval. In the late game, the missions generally revolve around the big-project funding account so individual funding periods have less significance.

### Decay Reputation each funding period?
This is the reputation decay that is applied each funding period. It will not decay below the minimum reputation level (see above). This decay is necessary to keep the Space Program Funding model from becoming overpowered.

> **Note:** Reputation decay in Kerbal Space Program can be harsh at high levels. For example, if your reputation level is 800 and you take a 10 point reputation hit, it actually lowers your reputation by 18 points. If you were get a 10 point reputation gain it actually only adds 2 points! The effect of this is that reputation decay at low levels isn't very harmful, but at higher levels can be vary costly.


