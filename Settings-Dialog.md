# Space Program Funding Settings
This dialog lets you control the underlying constants and behavior of the mod. Before making changes, read the documentation carefully as there could be non-obvious side effects that you should be aware of.

### Funding Interval
Funds will be calculated and applied every 30 days by default. This allows you to change the number of days for each funding period. The days are calculated from the home system and is correct even if you have some mod that changes the home system rotation rate. 

> **Note:** 30 days is a long enough that most contracts within the Kerbin system can be completed in one Funding Period so no vessel maintenance costs are applied and short enough that minimal warping to next funding period is needed.

### Funding Multiplier times Rep
This is the constant that is multiplied by the Reputation Level to get the gross funding level. This is the direct way to make the game richer or poorer. 

> **Note:** As an example in late-game, you might have a reputation of 800 and a multiplier of 2200 which yields a gross budget of 1,760,000. This isn't as large as it seems since the Space Center and vessel maintenance takes a cut and you will likely be diverting some funds to reputation gain to combat reputation decay since quick-contracts become rarer in the late game.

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
This, if true, means that non-discretionary spending that exceeds the funding level will not be extracted from the player's bank account, but rather just be forgiven. This feature only applies during some catastrophic condition where reputation is alarmingly low yet non-discretionary costs are high. For example, in the late game, you have a transport vessel that crashes and kills all Kerbals on board! This causes large reputation loss and could result in a condition where you would run out of funds necessary to recover your reputation up to a usable level and thus put the game into a death-spiral.

> **Note:** This setting defaults to false because there should be some real danger in letting your reputation get low. It makes the game more exciting when there are real consequences on the line.

### Stop Time-warp / Set KAC Alarm on funding period?
This will cause an alarm clock event to be added to Kerbal Alarm Clock (if it is installed) for each budget period. 

> **Note:** In the early game you will want to this to be true as missions are greatly affected by the funding interval. In the late game, the missions generally revolve around the big-project funding account so individual funding periods have less significance.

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
This specifies how many nominal reputation points are lost when a Kerbal dies or goes MIA. Higher values represent how much the Kerbal Space Program is concerned about Kerbal life.

> **Note:** If modeling NASA the value would be high, like 10-15. If modelling Soviet space agency, then a value of 0-5 would be more appropriate.
