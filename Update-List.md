# Srs Bot Update Changelog 🎉 
![](https://i.imgur.com/wXvsJov.png)
***
# Spotlight Update (Kinda)
## v1.11.0 (8/12/22)
* Updated Srs Bot to Discord.js v14 (discord pls half the changes were unnecessary😭 )
* `srs hangman` now actually has a hangman
* Minigames now have a built in stop button
* `srs hotseat` got a complete rework! Now you can hotseat into another channel and cleaned up DM clutter
* Added TechStat! Now you can laugh at our 95% attendance rate during a fucking blizzard
* TechStat also calculates COVID stats (and COVID breakdown) across the entire DOE system in case Cliff doesn't update them anymore
* Friendship ended with Carl Bot 🐢 `srs hallbind` is the new thing
* You can now spotlight messages with hallbind, set multiple hallbinds with the same emote (they'll all get tracked and updated), dynamically adjust hallbind criterias for individual channels or the server as a whole, and set exclusion zones to get the bot to ignore emotes there outright
* Hallbind now supports multiple emotes instead of being restricted to a specific one
* More ephemeral commands - now they don't have to know who ran `srs dm`
* `srs invite` actually generates an invite link now 🤯 
* I gave in to the uwu cult so now the bot has a headpat command
* Changed some of the srs bot roasts because they got kinda stale
* A whole lot of permissions checking and authenticating got added! Now some normie freshman can't writestream into a staff channel where srs bot has no write perms
* Alot of code optimizations (Steven says it's called refactoring but idk what that means) and organizing stuff. The Functions folder is a thing now

# The More Confusing Light Mode Update 💡 
## v.1.10.2 (12/20/21)
* 🎄 MERRY CHRISTMAS!!!!!!!!! IT'S A 2021 CHRISTMAS!!!!!
* 🎅 Revamped `srs christmas`! Now there's events again!
* ❄️ Revamped Christmas Music feature! Slap it in an voice chat and turn it into a 24/7 Christmas music loop!
* ⛄ Christmas posts from r/Christmas is back! Nostalgia ensues :(
* 🎁 Christmas greetings are back, along with a few... easter eggs

## v.1.10.1 (11/15/21)
* Cat will no longer bully light mode and find new exploits
* Added some POS tagging, pronoun anaphora thingy (help idk what I'm doing), and other stuff out there to flag anti-light mode posts
* Drastically expanded Srs Bot's dark mode attacking capabilities
* `srs combat` tweaked to make light mode more powerful
* Added timeout system for SLASH commands so your foodporn displays correctly
* Resolved some MongoDb Database issues

# Slash Commands! ⚡
## v.1.9.2 (9/24/21)
* BTHS Discord Confessions are a tricky mess with ~piece of shit~ Carl Bot - so we added `srs writeStream`
* Open sourced some more POS tagging code and basic chunking
 
## v1.9.1 (9/3/21)
It's the two year anniversary of srs bot! 😢 <br />

**Some Stats probs because Gabe has been snooping on the Tech Server!**<br />
* 800+ Commits on Srs-Running Branch (the main branch that controls srs bot deploys)
<img src="https://i.imgur.com/RRrltNh_d.webp?maxwidth=760&fidelity=grand" /> <br />
* 2 year procile
<img src="https://i.imgur.com/R1VnvYb.png" />
* It's basically a meme now, but Yeet() was a thing until March 2020 <br />
<img src="https://i.imgur.com/v8qBbNy.png" /> <br />
* $0 paid to Google Translate 
* Spent 0 credits on Google Translate API
 
## v.1.9.0 (9/2/21)
It took me like forever to add slash commands, but at last, here it is! <br />
* Forget all the prefix nonsense, we have the power of the SLASH
* Added customizable slowmode time limits
* Added ban durations - srs bot automatically unbans players after a set duration
* Revamped command syntax and UI so it's much cleaner now
* Added some sentiment analysis to defend light mode!
* This is called the slash update for a reason - Raiden Shogun now makes her way into `srs combat`!
* Updated code for `srs jobs`! It now works for the new google sheets API (they changed it in August)
* Added a headpat command for you weebs

# Summer + Job Update 🏖️ 
## v.1.8.0 (6/28/21)
AP Exams are over! So now we can have some consistent updates o.o
* `srs jobs` could be used to filter jobs in Asheree's thing!
* Added some more algorithms in Helpy.js for custom searching in < O(n) time
* Helpy.js now has some pretty cool features for comparing two items
* Updated dependencies! Now your data (hopefully) wouldn't be open sourced on Github
* `srs hangman` now displays guessed letters
* Added 250+ new sentences to `srs hangman` for you to guess
* srs bot gets a new fancy invite link makeover over on Discord Dev Portal
* Fixed a sword of revealing light bug where it does like 0 damage
* Added a brand new gamemode to `srs combat` 👀 Legends say you either die a hero... or live to be the villain


# Light Mode Update 💡 
## v.1.7.1 (4/26/21)
It's been a hectic month with the SAT, but we did something! <br />
We worked out a partnership with anti-srs bot and Asheree to bring you... `srs jobs`
* Added the job command, which allows you to browse through all the available jobs Asheree could find online. Note that these jobs are competitive and for high schoolers. The assumption is that you're from BTHS
* Created a system to turn google sheets endpoints into usable instances of the Job class
* Laid groundwork for filtering potential opportunities by name, deadline, field, etc.
## v.1.7.0 (3/24/21)
It's been a year since srs enrolled in the light mode defense committee... but this time, a challenger appears. <br />
Looks like it's anti-srs bot... and a Cat.
* Strenthened srs bot light mode roasts
* Reworked the regEx for roasting people so not everything with LAS in it gets exposed
* Revamped `srs rate` and `srs advice` with a completely different algorithm to stop substring exploiters
* srs becomes weaponized! Use `srs flashbang` to blind a poor dark mode user 
* Added a hangman minigame. Try to guess some BTHS Server quotes XD
* There's alot more party commands! Try `srs foodporn` and `srs seal`!
* Light mode fights back against kitty senpai. Use `srs combat` to start a combat minigame! If Dark mode wins, you did something wrong.
* Added helper files to automate some srs bot chores
* Srs took a course in astrology, and now can tell you about when the sun rises and sets
* Srs finally learns how to measure wind speed
* Adding seperate input stream to recieve input from non-commands
* Accidentally uploaded a password on github so the commit history is gone ;-;

# 2021 🎆 
## v.1.6.0 (1/26/21)
* Profile, help, and cat command have all been reworked (no longer text commands)
* Translate command now works after I replaced the deprecated API :P
* Rewrote srs bot to add command handlers
* Friendship ended with pure.js. That whole file was a pain anyways lmao
* Categorized command files
* Reworked the database features so it looks efficient
* Added database.js using collection data structure instead of arrays
* Change srs bot pfp because srs' pfp changed too
* Small quality of life changes to anon hotseat
* Unchristmas'd the bot until December next year

# Christmas Mini-Update 🎄 
## v.1.5.1 (12/23/20)
* Added srs christmas playSong and srs christmas stopSong
* Srs will now turn a vc into a christmas radio podcast channel XD
* What do you call those old radio channels again?

## v.1.5.0 (12/10/20)
* Remember when I told you the code is cleaned up? Well I was using an advanced technique there called lying
* Better formatting system for triggering srs easter eggs
* Added srs events folder for all things holiday
* Srs can send you a christmas image fetched straight from the reddit front page
* Srs can send recipes and music
* Srs communal playlist - suggest christmas music and watch it appear when someone wants music to listen to
* Added anonymous hotseat feature - essentially a reverse dm command you can use to play anon hotseat games

# Utility Update 🛠️ 
## v.1.4.1 (11/12/20) - Wow it's been half a year since srs bot first came out
* Revamped the whole code to functional programming paradigm (well... almost)
* Code should be easier to read now
* Added status codes to eliminate messy if else loop for certain user input error detection
* Garfield said I should add some control spam 
* Speaking of spam, spam tastes good
* Instead of arjun, srs bot now just chases after maths
* Added more triggerable easter eggs
* The college alum decides the political party of Rena is getting out of control and decides to yeet people in the hall of shame

## v.1.4.0 (9/16/20)
* Added srs translate
* Added Srs Tasks Reminder feature
* You can now use Srs Bot to jot down your daily plans, homeworks, tasks, agendas and access it from any server
* Integrated Srs with cloud databases
* Removed deprecated code
* srs bot wants to vomit after Arjun

# Moderation Update 👮‍♂️ 
## v.1.3.3 (7/21/20)
* Added srs weather advanced to report the latest weather updates instead of a general overview
* Added windspeeds
* uwu

## v.1.3.2 (7/23/20)
* Yet another code cleanup lmao

## v.1.3.1 (6/23/20)
* Added ability for users to send private dms through srs bot
* Moderators gain the ability to warn through srs bot
* Moderators can swing the ban hammer
* Moderators can turn on srs smart slowmode detection (srs bot uses the number of messages in an allotted timeframe to determine if slowmode needs to be enabled)
* Added ability for people with the right qualifications to do a group mention
* `srs weather` now tells you the rainfall and rainfall suggestions
* Polished code even more (god damn how many times are you going to polish)

# Party Fest! 🎈 
## v.1.2.2 (5/26/20)
* Polished srs bot code, about to launch a phat big update

## v.1.2.1 (3/28/20)
* Fixed bug where Srs goes to the dark side
* Fixed bug where Srs memes on light mode
* Taught Srs how to respond to bad yes no questions

## v.1.2.0 (3/19/20)
* Added fun commands so we don't get bored during quarantine
* Srs gives you advice 
* Srs rates the latest instagram trends
* Added `srs commands` for those that don't know how to use
* Dank Memer support now works
* Resolved a brainlet prefix bug
* Moving on to a pretty big update

# Software Stuff Happened ☁️ 📱 
## v.1.1.0 (3/17/20)
* Srs bot's prayers were heard- and now he is online 24/7 with the help of a cat
* OAUTH2 link works: Srs bot can be invited to any server now
* Srs profile color now matches Srs Bot
* Created offshore bot.js files not in Justin Language for paranoid variable detectors
* Hired this guy to clean up the code and add modularity
![](https://vignette.wikia.nocookie.net/b__/images/8/8a/030-EngineerMonkey.png/revision/latest?cb=20190921173641&path-prefix=bloons)

# Weather Update! 🌧 
## v.1.0.0 (3/14/20)
* Srs took an aerospace class and learned how to report the weather!
* Bot officially released because the original reason I made srs bot was so I know the weather
* Srs Wardrobe Control TM
* Justin spends 2 days finding out he has to use `JSON.parse()` to resolve a promise while meming himself in #technology

# Web Connectivity? 📶 
## v.0.4.2 (3/11/20)
* Successfully converted all code into Justin-literate language!
* Roll command finally works
* Begins to finally do what Srs bot is meant for
## v.0.4.1 (2/28/20)
* Minor bug fixes
* Abstracted some horribly complicated code
* And other quality of life changes so I know what I am doing!
## v.0.4.0 (2/27/20)
* Justin stops becoming a brainlet and actually googles how to upload github code!?
* Srs bot on github - and this wiki page looks new
* Egg Pudding successfully fumbles with HTML
* Enrolled Srs in the National Committee of Light - All light mode users around the world cheers as they sleep soundly, knowing Srs will make a mockery out of heathens 😄 

# Code Update 💻 
## v.0.3.0 (Some time in the Modern Era)
* Added Srs bot to testing platforms
* Added some lines of code to Srs bot
* Added the yeet blocks and stuff, and Srs instant responses
* Fixed a bug where people slide into Srs' dms and ask him out on prom dates

# Linking Stuff 🔗 
## v.0.2.0 (Some time ago)
* Updated Srs bot avatar to iconic red
* Srs bot is now on discord development portal!
* Srs bot finally has an access key!

# Basic Code Update ⭐️ 
## v.0.1.0  (Some time ago)
* Downloaded node.js
* Downloaded discord.js
* Created the file of Srs Bot
* I honestly don't know what I did here