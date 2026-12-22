# Grindwise
World of Warcraft Classic addon that logs loot, monster kills, honor and instances. Know exactly what your farm session has yielded.

**Author:** detroit

### What it is for
You can track your farming session and know how much gold/hour you make. Good for general grinding, instance item farming, rep farm, tradeskill work, honor farm, know how many you killed in a rare BoE farm, etc etc.

Grindwise now tracks Black Lotus picking and shows respawn timers! (need DBM addon for timer bars)

### What it does
* Tracks 
    * Shows Gold/Hour of active farming session
    * Farm session time with a stopwatch
    * Mob kills, counts how many of each mob was killed
    * Loot from mobs and quests
    * Herbalism, skinning and mining yield
    * Money loot, displays total gold collected
    * Shows loot vendor value in gold
    * Reputation gain per faction
    * XP gained
    * Skill levels
    * Honor gain, HKs, DKs, ranks kill count
    * Black Lotus pick time and location
    * Deaths
* Allows reporting farm results
* Display farm yield in a window with all looted items
* Allows filtering item poor and common items
* Save multiple farm sessions, you can switch to a different session and continue from where you left off. Read more about Sessions below.
* When a Black Lotus is picked, it will log the time, zone and coords. You can see it by clicking the BL in your session log
* If you have DBM installed, it'll start a timer for next spawn. It persists through logout / playing alts.

### How to install
* Download, extract (if zipped)
* Make sure folder doesn't have `-master` surffix
* Copy the `FarmLog` folder to your `WoW\Interface\AddOns` folder (the folder keeps this name, in game the addon is shown as Grindwise)

### How to use
* `/fl` - toggle logging on/off
* `/fl r` - reset log
* `/fl s` - shows log
* `/fl set <ITEMLINK> <GOLDVALUE>` - sets AH value of an item, in gold
* `/fl ah` - scan current AH prices with the auction house open. Incomplete auction rows are retried up to 10 times, half a second apart; any rows still unavailable are reported and omitted.

### Sessions 
Many times you pause your farming to do something else in game, like doing an instance and afterwards continue to farm herbs. So you want to know how much herb farming yields and how much the instance run has yielded, but these are two different sessions! That's why you can name sessions and switch between them according to what you're doing. 

Another thing is that the more time & data you have per session, the more accurate gold/hour metric you're going to see. For example, you can `/fl switch Herbing` when collecting herbs and `/fl switch Fishing` whenever you fish, do that for a week and you'll get a reasonably accurate gold/hour metric.

### Frequently Asked Questions
**Why do some items appear under "Unknown"?**
 When a loot log messages arrives, it does not contain the mob name that dropped it. Assuming that it came from the last killed mob because one may kill multiple mobs and later loot them all. So we need a loot window to appear, we then know what loot that mob dropped and make correct attribution.
 Sometimes, a loot is received without any loot window being opened, like for instance when someone in your group loots a mob with green item and you win the roll. In this case, the addon won't know which mob dropped it.
 This may also happen if you have addons like "Leatrix Plus" with "Fast loot" option enabled. This causes loot to be received before loot window is opened, so the addon doesn't know where it came from.


![Preview 1](Preview7.png)
![Preview 2](Preview5.png)
![Preview 3](Preview6.png)
![Preview 4](Preview.png)
![Preview 5](Preview3.png)

### Changes 
* 1.26
    * Start / Pause button in the main window
    * New session is created paused, logging begins when you press Start
    * Session history: every finished session is kept in the farm's session list
    * AH scan retries incomplete auction rows up to 10 times
    * Added `/fl time X`

### To do
* Track traded gold (for enchanting, etc)
* Show repair bill
* Allow custom attribution loot to certain mob
* Support multiboxing GPH
* Add button to a rename a farm
* Show menu when clicking items on list - delete/blacklist/hide/set AH price/reassign
* Show drop chances
* Allow filtering loot window by quality, green/rare/epic buttons
* Allow starting instance session on first hit
* Allow manually increasing/decreasing kill values
* Allow sending session report
* Show list of instances and times
* Show AH scan time
* Allow scanning using a UI button
* Allow to show specific lines from log in HUD
* Allow tracking rested XP
* With auto instance switch ON, return to previous farm when leaving instance
* Sum consumes value on "Consumes" row
* Disable logging of trades somehow, unless enabled

### MIT License
Copyright 2026 detroit

Based on the original FarmLog, Copyright 2019 https://github.com/E1ila

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
