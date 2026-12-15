# Slot-Game 



# HOW TO USE WEBGL
In Unity, install Web Build Support through Unity Hub (Installs → your Unity version → Add modules), if you haven't already.
Go to Edit → Project Settings → Player → Web → Publishing Settings and set Compression Format to Disabled.
Click Slots → 2. Build WebGL. The result goes into the Build/WebGL folder.
2. Play it on your own computer
Go to File → Build Profiles and select Web.
Click Build And Run.
Unity opens the game in your browser. The address bar should start with http://localhost.
Click SPIN and play.

Don't double-click index.html. That opens it as a local file, and the browser blocks it with the "Failed to download file" error.



# ABOUT THE GAME

Lucky Slots is a classic 3-reel slot machine built in Unity. You start with 1000 credits and each spin costs 10. Press SPIN, and the three reels spin and stop one after another from left to right. If all three symbols on the middle red line match, you win credits.

How to play

Press SPIN. The bet of 10 credits is taken from your balance.
Wait for the reels to stop.
If all three symbols on the red line match, you win. The prize is your bet multiplied by that symbol's multiplier.
If you run out of credits, press SPIN again to restore them.

Symbols

Cherry, Lemon, Bell and Seven: the rarer the symbol, the bigger the prize, up to 25x your bet for Seven.
Wild: replaces any other symbol. Three Wilds pay 50x.

What makes it work well

Smooth reel animation that slows down naturally and settles with a small bounce.
A fair, weighted random number generator. The result is chosen before the reels move.
Sound effects and a win animation.
Runs in the browser as a WebGL build.
