# Space Program Funding
<img align="right" src="/JoeBostic/SpaceProgramFunding/wiki/images/ControlDialog.png"> A mod for Kerbal Space Program that grants a funding allowance per month based on reputation. The funds can be spent on vessels, science points, building reputation (PR), or even saved for a big mission -- all with various benefits and limitations. Play the game like a real Space Program!

**[Github releases](https://github.com/JoeBostic/SpaceProgramFunding/releases)** \
**[[How to Play]]** \
**[GitHub Issues](https://github.com/JoeBostic/SpaceProgramFunding/issues)** \
**[[MIT License]]** for code \
**[[Creative Commons License]]** for icon \
**[[Compatibility Issues]]** \
**KSP Version : 1.7.x**

## Inspiration
This mod was inspired by and based upon the excellent mod (MonthlyBudgets) by _severedsolo_. I liked how that mod changed the character of Career games and breathed new life into gameplay. Due to that mod no longer being supported and the many new features I wanted to add, this mod was created as a replacement.

## What does this mod do?
**Space Program Funding is designed for use with Career games. It has no purpose in Science or Sandbox games.**

Space Program Funding mod replaces the normal way of acquiring funds -- through completing contracts. Contracts are still available, but mostly have their fund rewards changed into reputation rewards. World-First milestones have the fund reward converted into reputation reward. Funds are given to the player on a monthly basis according the player's reputation level. The calculation is a simple reputation number multiplied by a coefficient constant. Funding is handled like a government agency in that if your funds on hand are below the calculated amount, it will be topped up. If your funds are above this amount, you will receive no extra funds that month as "you already have enough".
## Why use this mod?
The stock game plays out like a private commercial space program. This mod allows it to play out like a government agency. Think of it like Kerbal Aeronautics and Space Administration (KASA). You never really run out of money, but you also never have too much either. Saving for a big project is part of your strategic planning, but also you are encouraged to try experimental missions on a whim since there is a "use it or lose it" mentality with funds as the month end approaches. Funding stays a relevant part of gameplay even through the end-game. As a bonus, there is less need to run boring passenger contracts just to fund the more fun missions.
## How to install this mod?
<img align="left" src="/JoeBostic/SpaceProgramFunding/wiki/images/SpaceProgramFunding.png"> Copy the `SpaceProgramFunding` folder into the `GameData` folder. An icon will appear in the button bar. Clicking this button brings up the mod's in-game control dialog, but the default behavior should be just fine for the early game. You will notice a chunk of cash deposited into your account every 30 days. Enjoy.
## How do I use this mod?
Play the career game normally. As your reputation rises, so will your bank account at the end of each month. Check out the [[detailed instructions|How to Play]] on what all the basic controls mean, how they function, and why you would change these to suit your changing goals.
## What do all the optional settings mean?
The optional settings can be edited through a secondary in-game pop-up or edited in the configuration file(s) directly. They allow a bewildering amount of powerful control. Before altering these, make sure you have a good understanding of what the effect will be. See [[the documentation|Settings Dialog]] for these settings.

***
# Reputation!
This mod bases nearly everything on your Reputation level. It is important to know roughly how the stock game handles reputation changes. Reputation can go as high as 1000. The blue portion of the reputation gauge starts at 800. When reputation is added, the actual reputation added is _reduced_ by a factor that depends on your current reputation. When reputation is subtracted, the actual reputation subtracted is _increased_ in a similar fashion.

> **For example:** If your current reputation is at 800 and you complete a contract that awards 10 reputation, the actual reputation added is about 2! If you failed a contract and it says it will reduce your reputation by 10, it would actually reduce your reputation by about 18!

> **Another example:** If your current reputation is 100, then adding 10 points would actually only add about 9 points. Subtracting 10 points would actually subtract about 11 points.

From these examples you can see that when your reputation is high, it becomes much harder to raise and very easy to lower. This mod uses this stock game algorithm for reputation changes. Keep that in mind when diverting funds toward reputation gain and any other reputation changing actions this mod carries out (such as when a Kerbal dies).
***