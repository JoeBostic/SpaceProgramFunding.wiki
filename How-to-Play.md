Using this mod is largely a passive exercise. Just play the career game normally and you will receive funds each month (30 days). The funds you receive is directly a factor of your current reputation so complete missions and do World Firsts to raise your reputation level.

Through the natural course of gameplay, your reputation will rise and thus the funds available to launch more advanced missions will rise to match. There should be no imperative to complete contracts just for their money reward.

> Reputation is the currency of the Kerbal Space Program. Become the darling of the government and funds will flow. 

## Control Dialog
As you play the game, you will want to adjust some parameters. These parameters represent the decisions you would make if you were in charge of a real space program. The control dialog appears when you click the Mod's button.

### Next Funding Period
Shows time until the next funding period. When that time expires, the funding logic will take place and funds will be deposited into your account according to the rules of the mod. That is, if your current balance is below the calculated funding level, your account will be topped up to match. If your current balance is above this amount, you receive nothing extra since the Kerbal government thinks you "already have enough."

### Current Reputation
Shows your current reputation as a number. Your reputation number can go as high as 1000. For reference, the blue area of the game's reputation bar begins at 800. This number directly affects the Gross Budget calculation. Do contracts and perform World First's to raise your reputation.

### Estimated Gross Funding
This is the funding level as calculated from just the current reputation. Since this is calculated from the current reputation, it is only an estimate since reputation level can change by the time of the next funding period.

### Space Center Costs
Shows the costs for maintenance of all the space center structures. This is non-discretionary spending and covers costs such as un-named staff wages, electricity, and janitorial services. The cost rises as the facility is upgraded. Note that the Runway and Launch-Pad have no cost for these services regardless of their upgrade level. Facilities at level 1 (as they start the game as) have no maintenance cost.

### Assigned Kerbal Wages
Kerbal astronauts that are on assignment (i.e., not sitting idle in the Astronaut Complex) are paid a wage that reflects hazard pay. Their pay is calculated as a base wage multiplied by their experience level. This is non-discretionary spending.

### Unassigned Kerbal Wages
Kerbal astronauts that are sitting idle in the Astronaut Complex also get paid, but at a lower rate. Their pay is calculated as a base wage multiplied by their experience level. This too is non-discretionary spending.

### Vessel Maintenance
This is the ongoing cost for active vessels. Each vessel in flight is presumed to have some ground staff, office space, and equipment dedicated to that mission. The cost is derived from the weight of the vessel -- small vessels have a very small maintenance fee whereas large space stations require a proportionally larger maintenance fee. If you can launch and recover before the next funding period begins, then there will be no maintenance cost incurred. Yay for quick missions!

### Launch Costs
This is the one-time costs for launching vessels that have occurred during the current funding period. The costs will be deducted at the start of the next funding period. This is a non-discretionary cost. It primarily covers repairing the damage incurred by a launch. The bigger (heavier) the vessel, the more damage there is to repair. Space planes that take off from the Runway generate no maintenance cost! It is presumed that wheels cause no significant damage. Yay Space planes!

### Estimated Net Funding
Shows the total funding level if the budget period were to end right now. Of course the factors that affect this number can change between now and the start of the next funding period, so this is just an estimate. It is the Net Funding that is used when determining what you receive.

### Set Alarm-Clock on funding period?
This will cause an alarm clock event to be added to Kerbal Alarm Clock (if it is installed) for each budget period. 

> **Note:** In the early game you will want to this to be true as missions are greatly affected by the funding interval. In the late game, the missions generally revolve around the big-project funding account so individual funding periods have less significance so you will likely turn it off. In the late game, you'll likely withdraw funds from the big-project reserve much less frequently than each month.

### Divert funds to Public Relations?
This toggle lets you divert some net funds to raising your reputation. The conversion rate is 10,000 funds for 1 reputation point. This is extremely inefficient in the early game when funds and reputation is low and reputation is easy to raise by completing quick contracts. It becomes more useful in the late game to help fight against reputation decay or to recover from unfortunate reputation hit such as if a Kerbal dies. Unless you have a specific reason to turn this option on, leave it off as performing contracts is generally the more effective way of raising reputation.

> **NOTE:** Reputation points added follow the same diminishing returns behavior used throughout stock KSP. This means that adding reputation points when your reputation is already high will actually result in fewer points added than the nominal amount. For example, if you are at reputation level 800 and add 10 reputation points, only about 2 reputation points will actually be added. Diverting funds toward reputation can be inefficient, but if the funds would otherwise be wasted, maybe it can be a good investment.

### Funds Diverted (to reputation)
This is a slider that lets you control how much of your net funding is diverted to raising your reputation. Don't use the slider to turn off this behavior, but rather use the above toggle.

### Divert funds to science research?
This toggle lets you divert some net funds to creating science points. The conversion rate is 10,000 funds for 1 science point. This is not very efficient and should only be used in the late game when funds are high and there are long periods where you are spending little and science points are in demand. Note: For every science point gained in this fashion you will lose one Reputation point. 

> **Note:** Reputation lost is in discrete points -- one point per science point. This is unlike other reputation changes that have diminishing returns effect that stock KSP uses. This means that researching 10 science points at reputation level 800 results in the same reputation loss (10 points) as if researched at a reputation level 100.

### Funds Diverted (to science)
This is a slider that lets you control how much of your net funding is diverted to creating science points. Don't use the slider to turn off this behavior, but rather use the above toggle.

### Divert funds to Big-Project reserve?
This is a very handy way of storing up funds into a separate account -- think of it as a Savings-Account -- that can be withdrawn later for funding a big project. The maximum amount you can store is a factor of your reputation level and whatever funds are transferred to this account suffer a transaction fee. Only use this feature if you have lots of leftover funds each period or you are in dire need of a large chunk of funds that exceed normal funding level.

### Funds Diverted (to big-project fund)
This is a slider that lets you control how much of your net funding is diverted to the big-project account. Don't use this slider to turn off this behavior, but rather use the above toggle.

### Extract All Funds
This is an optional button that will appear if you have funds in your big-project account. It lets you extract all the funds with a single click. There is no fee for this, but partial extraction from this budget is not allowed. It also shows how much is in your big-project account and how much it can hold.

### Settings button
This brings up the settings dialog that shows and lets you edit all the underlying constants used by the mod. This exists only for hard-core players as changing these numbers can have unexpected effects unless you really understand how they work. For a detailed explanation of each setting value, see the [[Settings Dialog]] documentation.